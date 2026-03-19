# mall

一套基于 Spring Boot 2.7 的电商系统后端项目，采用多模块架构，涵盖后台管理、前台门户和商品搜索等核心功能。

## 项目模块

| 模块 | 说明 |
| --- | --- |
| mall-common | 公共工具类、通用返回结果封装、Redis 配置等 |
| mall-mbg | MyBatis Generator 自动生成的数据库实体类与 Mapper |
| mall-security | Spring Security 安全认证模块（JWT） |
| mall-admin | 后台管理系统接口（商品、订单、营销、权限管理等） |
| mall-portal | 前台门户接口（购物车、下单、会员等） |
| mall-search | 基于 Elasticsearch 的商品搜索服务 |
| mall-demo | 示例演示模块 |

## 技术栈

- Spring Boot 2.7
- MyBatis / MyBatis Generator
- Spring Security + JWT
- Redis
- Elasticsearch
- MySQL
- Swagger (Springfox 3.0)
- Docker 部署支持
