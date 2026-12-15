# 做智能的姚老师

我做智能家居系统调试和项目交付。这里整理了从规划地址、画施工图到现场调灯会用到的工具，以及一个可以在线体验的卧室模型。

## 组地址规划与灯光调试

| 项目 | 适合什么时候用 | 从这里开始 |
| :--- | :--- | :--- |
| [**KNX FlowGen**](https://github.com/appleyancheng-art/KNX-FlowGen) | 新项目要规划组地址，或手里已经有现场 Excel、ETS6 XML，要整理成网关配置和交付清单。 | [Windows 正式版](https://github.com/appleyancheng-art/KNX-FlowGen/releases/latest) · [中文手册](https://github.com/appleyancheng-art/KNX-FlowGen/blob/main/docs/KNX_FlowGen_User_Manual_CN.pdf) |
| [**DALI Toolkit**](https://github.com/appleyancheng-art/Dali-Toolkit) | 在 Windows 上用 AI 查找灯具、调整亮度和色温。先预览效果，满意后再保存场景。 | [第一次使用](https://github.com/appleyancheng-art/Dali-Toolkit/blob/main/GET-STARTED.md) · [调试示例](https://github.com/appleyancheng-art/Dali-Toolkit/blob/main/PROMPTS.md) |

## 施工制图与批量出图

**手上是装修底图和智能方案** → [睿光 CAD 施工对接图](https://github.com/appleyancheng-art/rigvon-cad-automation)  
在 Mac 版 AutoCAD 上布置设备、绘制线路、检查标注，交付可编辑的 DWG 和 A3 图册。[查看项目配置示例](https://github.com/appleyancheng-art/rigvon-cad-automation/blob/main/examples/project_spec.example.json)

**手上已有画好的 DWG** → [CAD 批量转 PDF](https://github.com/appleyancheng-art/cad-to-pdf)  
用 Mac 版 AutoCAD 2026 识别模型空间里的图框，按排、列或指定图框导出分图，并生成带书签的合订本和 ZIP。[查看命令示例](https://github.com/appleyancheng-art/cad-to-pdf#cli)

## 业务接入与空间演示

- [**睿光 CRM 接入包**](https://github.com/appleyancheng-art/rigvon-crm-agent) · 已有 CRM 授权的同事，可以按[接入指南](https://github.com/appleyancheng-art/rigvon-crm-agent/blob/main/AGENT_SETUP.md)连接 AI 助手，查客户、做方案、整理报价。
- [**濮院卧室空间推演**](https://github.com/appleyancheng-art/puyuan-bedroom-model) · [打开三维模型](https://appleyancheng-art.github.io/puyuan-bedroom-model/?v=halfwall1200r1)，切到俯视，打开“人物与坐姿空间”，看看梳妆凳拉出后还剩多少过道。

---

各项目的运行条件、授权和使用范围见对应仓库。反馈问题时请隐去图纸、客户信息和访问凭据。

[导航更新记录](https://github.com/appleyancheng-art/appleyancheng-art/blob/main/CHANGELOG.md) · 2026-12-16
