# 基于SpringBoot+Vue的退货换货逆向物流管理系统

**项目编号** `NEW-030`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-030，基于SpringBoot+Vue的退货换货逆向物流管理系统」。具体材料以回复为准。

## 项目简介

把退货申请、审核、寄回、收货质检、退款/换货、责任判定串成闭环，每个节点有状态和时间戳，质检结果决定责任归属，数据回流到商品质量分析。

**退货是电商最乱的一环**　买家寄回了、仓库没收到、退款却已经打了。换货要走两次物流，责任在谁说不清，退货率高的商品也没人复盘。

#### 适用角色

- **买家**　申请退货/换货、填写物流、查看进度。
- **客服**　审核申请、协商方案、处理争议。
- **仓库**　收货、质检、判定责任、入库。
- **运营**　退货率分析、商品质量复盘。

#### 核心功能

**申请与审核**

- **在线申请**　选原因、传图、选退货方式。
- **自动校验**　超出售后时效直接拦截。
- **客服审核**　同意、拒绝或改判仅退款。

**逆向物流**

- **寄回登记**　买家填单号，系统抓轨迹。
- **收货核对**　扫码确认，超时未到提醒。
- **换货发出**　质检通过后自动生成新订单。

**质检与定责**

- **质检判定**　完好/影响二次销售/质量问题。
- **责任划分**　质量问题商家承担运费。
- **争议处理**　判责有异议由客服介入。

#### 业务流程与规则

**核心业务流程**

买家提交退货或换货申请，选择原因并上传凭证。客服审核，通过后生成退回地址与退回单号。按质检结果退款、换货发出或拒收退回。数据归集到商品退货率与原因分布。

**关键业务规则**

签收后超过 7 天的退货申请自动拒绝，质量问题除外。质检为「影响二次销售」时运费由买家承担，且可拒绝退款。换货单只能生成一次，再次换货需重新申请。退货率超过 15% 的商品自动进入质量复盘清单。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **退换申请**　相关记录包括申请单号、原订单、买家、退货退款、仅退款、换货、申请原因、凭证图片、待审、已同意、已寄回、已收货、已完成、已拒绝。
- **退回物流**　相关记录包括申请单、承运商、运单号、寄出时间、到达时间、待寄、运输中、已签收。
- **质检记录**　相关记录包括申请单、质检员、完好、影响二次销售、质量问题、质检说明、质检照片、质检时间。
- **换货单**　相关记录包括申请单、新订单号、换出商品、发货时间、待发、已发、已签收。
- **退货统计**　相关记录包括商品、月份、销量、退货量、退货率、主要原因。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用退换申请、退回物流、质检记录定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-030/10.jpg)

### 功能要点

- 申请与审核

- 逆向物流

- 质检与定责

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-030」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
