# 沉浸式剧场场次预约与门店管理系统

**项目编号** `042`  
**技术栈** Spring Boot / Vue / MySQL

**项目源码收费出售。** 需要源码、SQL 或配套资料，请通过[购买说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「购买项目 042，沉浸式剧场场次预约与门店管理系统」。具体价格、材料清单与交付方式以双方确认为准。

## 项目简介

面向小型沉浸式剧场、互动演艺门店和实景体验馆，统一管理主题项目、演出场次、演员排班、观众预约、到店核验、道具准备和服务评价。系统以门店日常运营为核心，不涉及专业票务分销和复杂座位选座算法。

系统同时校验场景房间、演员班组、道具准备和清场间隔，对资源冲突给出明细并推荐可调整的前后时段。

#### 适用角色

- **观众**　浏览主题与场次、提交预约、维护同行人、查看入场信息和评价。
- **前台人员**　登记预约、核验入场、记录线下收款、处理改期和退订。
- **演职人员**　查看排班、确认到岗、提交场次记录和异常说明。
- **门店经理**　维护主题、场次、人员、房间、道具、统计和审批。

#### 核心功能

**主题与门店展示**

展示主题背景、适玩人数、时长、年龄限制、惊吓程度和注意事项。支持按门店、日期、主题类型、剩余名额和场次状态筛选。展示门店地址、营业时间、交通指引和服务须知。

排期时检查房间占用冲突和停用状态。

**场次排期管理**

配置最低成团人数、人数上限、入场截止时间和场次负责人。支持批量生成周期场次、临时停演和改期通知记录。

**预约与同行人管理**

观众提交联系人、同行人数和安全事项确认，生成唯一预约编号。系统实时校验剩余容量，禁止超额预约和重复占用名额。支持前台代客登记、预约改期、人数变更、取消和退款记录。

**演职人员排班**

为主题维护角色及所需人数，为具体场次分配演员、主持人和场务。自动提示人员时间冲突、请假冲突和角色缺员。

**入场核验与场次执行**

前台按预约编号核验，记录已到、迟到、缺席和临时加人。演出结束记录实际开始/结束时间、完成状态和事件说明。

**道具与耗材管理**

维护道具编号、类别、存放位置、适用主题、状态和图片。场次可生成道具准备清单，记录领用、归还、损坏和送修。

**线下收费与评价**

记录预约应收、线下实收、优惠、退款、收款方式和经办人。不接入在线支付，仅提供财务台账和日结汇总。观众可对主题体验、演职服务、环境和安全感进行评价。

**系统管理**

提供用户、角色、菜单、字典、公告、登录日志和操作日志管理。门店人员仅访问所属门店数据，管理员可查看全部门店。

**数据统计需求**

首页展示今日场次、预约人数、到场率、场次收入、异常数和平均评分。图表包括预约趋势、主题热度、门店上座率、演员场次排行、取消原因和道具状态分布。

#### 业务流程与规则

**关键业务流程与规则**

主题维护 → 房间与场次排期 → 演员排班 → 观众预约 → 场前检查 → 入场演出 → 日结评价。场次人数低于最低成团数时，由经理决定继续、改期或取消。取消场次必须保留原因、处理人和受影响预约记录。

- **主流程**　场次发布→用户预约→门店确认→布景准备→检票体验→复盘归档。

#### 系统设计

**技术与运行要求**

数据库采用 MySQL 8，运行环境为 JDK 17、Node.js 18、Maven 3.9。采用 RESTful 风格接口，统一分页、校验、异常、时间格式和权限控制。列表页必须分页，菜单按角色动态加载，关键状态变化保留操作日志。

#### 可演示的业务场景

**验收范围**

完成主题、门店、场次、预约、排班、核验、道具、异常、收费和评价完整流程。提供至少两个门店、多个主题和不同月份的真实分布测试数据。不要求在线支付、第三方票务分销、复杂选座和灯光设备自动控制。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/042/10.jpg)

### 功能要点

- 主题与门店展示

- 门店空间管理

- 场次排期管理

- 预约与同行人管理

- 演职人员排班

- 入场核验与场次执行

- 道具与耗材管理

- 异常事件管理

### 演示视频

原项目包含演示视频。联系时发送「购买项目 042」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
