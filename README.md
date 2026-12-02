# 基于SpringBoot+Vue的毕业生离校系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校毕业季离校事务的一体化协同办理平台，针对纸质离校单往返盖章繁琐、图书宿舍与财务信息割裂、档案转递易出错及缺乏全局统计等痛点，构建“离校清单核验—专项自动联动—档案转递追踪—电子离校单与领证预约”数字化闭环，实现毕业生一站式自助办理与多部门高效审批。

系统基于 Spring Boot、MyBatis-Plus、MySQL 与 Vue 3、TypeScript 前后端分离架构，通过 JWT 令牌与路由守卫隔离毕业生与管理员双端权限。内置状态联动引擎实时同步专项核验与离校进度，全部必办环节通过后解锁领证预约并锁定已办结表单，集成 ECharts 看板统计办结率与去向分布，适合作为毕业设计及高校信息化参考。

## 主要功能模块

- **统一认证与角色分流**：支持账号密码登录与毕业生自助注册，注册时自动读取启用中的离校部门并初始化个人离校环节；通过 JWT 令牌、后端拦截器与前端路由守卫严格隔离毕业生与管理员双端权限
- **毕业生离校总览**：展示个人学籍名片、环形总体办结进度及六大必办环节状态卡片，支持点击待还图书、待结费用、档案状态与领证卡片直达对应办理页，并同步浏览置顶离校通知
- **个人离校清单与审批**：毕业生可查看各办理部门地点、负责老师及联系电话，针对未通过环节上传佐证材料提交审核；管理员支持按关键词、部门与状态多维筛选，执行快捷通过或弹窗填写意见驳回
- **图书借阅清查联动**：毕业生在线查看在借、已还及超期赔付记录并确认归还，名下在借图书全部清零后自动将图书馆离校环节置为已通过；管理员支持新增借阅记录、确认归还与删除管理
- **宿舍退宿验收与锁定**：毕业生填报楼栋、房间与床位号，确认钥匙归还与水电结清并上传寝室照片提交验收，同步宿管环节为审核中；宿管审核设施状态与赔偿金后标记通过或需整改，验收通过后表单自动锁定
- **离校费用线上结算**：支持学费、住宿水电费、图书滞纳金、物品赔付及一卡通退费等账单查询与凭证上传确认结算，待结账单清零后自动同步财务环节为已通过；管理员支持开具账单与标记结清
- **毕业去向与档案转递**：毕业生填报五类毕业去向、接收单位与邮寄地址并上传调档函，提交后同步档案环节为审核中；管理员审核通过并录入邮寄方式与机要/快递单号后标记已寄出，寄出后表单自动锁定防篡改
- **电子离校单与领证预约**：自动生成 GC 前缀电子离校核验单与部门签章状态，全部必办环节通过后解锁毕业证与学位证领取预约（支持本人领取或委托代领）；管理员录入双证编号并核销发放
- **离校数据可视化看板**：管理员端展示毕业生总数、待审环节、已领证书与待回咨询四大指标卡片，集成 ECharts 双系列柱状图与环形饼图分析各部门核验进度及毕业去向分布，并统计各学院办结率
- **服务运维与个人中心**：管理员支持离校环节增删改与启停配置、置顶公告发布、咨询申诉回复及用户账号与密码重置；毕业生与管理员均可在个人中心上传头像、维护基本资料与修改登录密码

## 技术架构

- **后端**：Spring Boot + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E5%AD%A6%E7%94%9F%E9%A6%96%E9%A1%B5.png" alt="学生首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E7%A6%BB%E6%A0%A1%E6%B8%85%E5%8D%95.png" alt="离校清单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E6%A1%A3%E6%A1%88%E5%8E%BB%E5%90%91.png" alt="档案去向" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E8%AF%81%E4%B9%A6%E9%A2%86%E5%8F%96.png" alt="证书领取" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E7%AE%A1%E7%90%86%E5%91%98%E7%9C%8B%E6%9D%BF.png" alt="管理员看板" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E7%A6%BB%E6%A0%A1%E5%AE%A1%E6%89%B9.png" alt="离校审批" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E9%80%80%E5%AE%BF%E9%AA%8C%E6%94%B6.png" alt="退宿验收" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/graduationclearance/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
