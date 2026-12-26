# Spring Boot 從入門到專案實踐 - 程式碼清單

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | 繁體中文 | [Deutsch](README.de.md) | [Español](README.es.md)

## 關於本書

《Spring Boot 從入門到專案實踐》是一本基於 Spring Boot 3.4.x 與 Java 21 的企業級開發實戰書，從自動設定等核心機制一路講到生產級多租戶架構，目標是讓讀者不僅「會用」Spring Boot，更理解「什麼時候用」「為什麼這樣用」，並具備交付生產級應用的能力。

全書 56 章，兩個完整生產級專案貫穿始終：建築工程實驗室管理系統（Spring Boot 3.4.1 + PostgreSQL 18）與 SaaS 多租戶統一身份管理平臺（Spring Boot 3.4.0 + PostgreSQL 18），案例章程式碼全部繫結真實可跑工程；路線從專案初始化、資料訪問、事務與測試，延伸到 OAuth 令牌簽發、多租戶資料隔離，直至 Kubernetes 部署，學完能獨立交付完整的 SaaS 身份管理系統。如果你是一名有一年及以上程式設計經驗、熟悉 Java 與 Spring MVC 的開發者，這本書適合你：希望用 Spring Boot 提升開發效率的後端工程師、需要一個人走完從需求到部署全流程的獨立開發者或小團隊成員，以及對 Spring Boot 3.x 新特性感興趣的技術愛好者。

## 本書特點

**第一，應用目標驅動。** 每一章開頭都明確「學完這章你能交付什麼」，並且這些目標都是真實的可交付成果。

**第二，兩個完整生產級專案。** 建築工程實驗室管理系統與 SaaS 統一身份管理系統兩個企業級案例貫穿始終，案例工程已凍結 tag，clone 即跑。

**第三，擴充套件機制的實戰組合。** 用對比表格和決策框架幫你建立「什麼時候用、為什麼這樣用」的選擇直覺，而非死記最佳實踐。

**第四，生產級終點線。** 從自動設定一路推進到多租戶架構與 Kubernetes 部署，讀完即具備獨立交付生產級 Spring Boot 應用的能力。

## 案例倉庫

| 倉庫名 | 說明 |
| :--- | :--- |
| [lab-management-system-springboot](https://github.com/zcqiand/lab-management-system-springboot) @ v0.1.47-20260926 | 基於 Java 21 / Spring Boot 3.4.1 / PostgreSQL 18 的建築工程實驗室管理系統實戰專案，覆蓋檢測樣本、檢測專案目錄與報表流程等業務模組 |
| [saas-identity-platform-springboot](https://github.com/zcqiand/saas-identity-platform-springboot) @ v0.2.34-20260926 | 基於 Java 21 / Spring Boot 3.4.0 / PostgreSQL 18 的 SaaS 多租戶統一身份管理平臺實戰專案，覆蓋多租戶、JWT 認證、OAuth 令牌與審計攔截 |

> 配套案例倉庫為獨立可跑工程，已凍結 tag，含完整測試與 CI，clone 即跑。

## 程式碼清單說明

本書所有程式碼清單均收錄於本目錄，對應書稿中「程式碼清單 N-M」標題塊。

### 執行環境

```bash
# 环境要求：JDK 21 + Maven 3.9+（案例仓库为 Spring Boot 3.4.x 工程），另需 PostgreSQL 18 数据库
java -version
mvn -version
docker run --name pg18-book -e POSTGRES_PASSWORD=pg123456 -p 5432:5432 -d postgres:18
# 克隆案例仓库、切到冻结 tag 后编译并启动（以实验室管理系统为例）
git clone https://github.com/zcqiand/lab-management-system-springboot.git
cd lab-management-system-springboot && git checkout v0.1.47-20260926
# 数据库连接按仓库内 resources 配置文件调整为实际环境
mvn clean package
mvn spring-boot:run
# 运行单个清单文件：Java 清单为案例仓实码摘录，放回 src/main/java 对应包路径后随工程编译运行
mvn compile
# 运行工程自带测试
mvn test
```

### 目錄結構

```
src/
├── 代码清单1-* … 代码清单56-*   # 第 1-56 章，共 561 个清单文件（命名「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全部清单索引（title/lang/chapter_file/line/extracted_file/source）
```
