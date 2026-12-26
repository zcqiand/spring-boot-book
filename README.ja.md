# Spring Boot 入門からプロジェクト実践まで - コードリスト

[English](README.md) | 日本語 | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## 本書について

『Spring Boot 入門からプロジェクト実践まで』は、Spring Boot 3.4.x と Java 21 をベースにしたエンタープライズ開発の実践書です。自動設定などのコアメカニズムから本番レベルのマルチテナントアーキテクチャまで一貫して解説し、読者が Spring Boot を「使える」だけでなく、「いつ使うか」「なぜそう使うか」を理解し、本番レベルのアプリケーションを納品できる能力を身につけることを目指しています。

全 56 章、2 つの完全な本番レベルプロジェクトが全体を貫きます。建築工事実験室管理システム（Spring Boot 3.4.1 + PostgreSQL 18）と SaaS マルチテナント統合アイデンティティ管理プラットフォーム（Spring Boot 3.4.0 + PostgreSQL 18）で、ケース章のコードはすべて実際に実行可能なプロジェクトに紐付けられています。ルートはプロジェクトの初期化、データアクセス、トランザクションとテストから始まり、OAuth トークン発行、マルチテナントのデータ分離を経て、Kubernetes デプロイまで至るものです。学び終えれば、完全な SaaS アイデンティティ管理システムを独自に納品できるようになります。1 年以上のプログラミング経験があり、Java と Spring MVC に精通した開発者に適しています。Spring Boot で開発効率を高めたいバックエンドエンジニア、要件からデプロイまでの全工程を一人で担当する必要がある個人開発者や小規模チームのメンバー、そして Spring Boot 3.x の新機能に関心がある技術愛好家におすすめです。

## 本書の特徴

**第一に、アプリケーション目標駆動です。** 各章の冒頭で「この章を学び終えたら何を納品できるか」を明示し、その目標はすべて実際に納品可能な成果物です。

**第二に、2 つの完全な本番レベルプロジェクトです。** 建築工事実験室管理システムと SaaS 統合アイデンティティ管理システムという 2 つのエンタープライズ級ケースが全体を貫きます。ケースプロジェクトはタグを固定済みで、clone すればすぐに動きます。

**第三に、拡張メカニズムの実践的な組み合わせです。** 比較表と意思決定フレームワークを通じて、「いつ使うか、なぜそう使うか」という選択の直感を養います。ベストプラクティスの丸暗記ではありません。

**第四に、本番レベルのゴールラインです。** 自動設定からマルチテナントアーキテクチャと Kubernetes デプロイまで一気に進め、読み終えれば本番レベルの Spring Boot アプリケーションを独自に納品する能力が身につきます。

## ケースリポジトリ

| リポジトリ名 | 説明 |
| :--- | :--- |
| [lab-management-system-springboot](https://github.com/zcqiand/lab-management-system-springboot) @ v0.1.47-20260926 | Java 21 / Spring Boot 3.4.1 / PostgreSQL 18 をベースにした建築工事実験室管理システムの実践プロジェクト。検体、検査項目カタログ、帳票フローなどの業務モジュールをカバー |
| [saas-identity-platform-springboot](https://github.com/zcqiand/saas-identity-platform-springboot) @ v0.2.34-20260926 | Java 21 / Spring Boot 3.4.0 / PostgreSQL 18 をベースにした SaaS マルチテナント統合アイデンティティ管理プラットフォームの実践プロジェクト。マルチテナント、JWT 認証、OAuth トークン、監査インターセプトをカバー |

> 同梱のケースリポジトリは独立して実行可能なプロジェクトで、タグを固定済みです。完全なテストと CI を含み、clone すればすぐに動かせます。

## コードリストについて

本書のすべてのコードリストは本ディレクトリに収録されており、原稿中の「代码清单 N-M」の見出しブロックに対応しています。

### 実行環境

```bash
# 環境要件：JDK 21 + Maven 3.9+（ケースリポジトリは Spring Boot 3.4.x プロジェクト）、および PostgreSQL 18 データベース
java -version
mvn -version
docker run --name pg18-book -e POSTGRES_PASSWORD=pg123456 -p 5432:5432 -d postgres:18
# ケースリポジトリを clone し、固定タグに切り替えてからビルド・起動します（実験室管理システムを例に）
git clone https://github.com/zcqiand/lab-management-system-springboot.git
cd lab-management-system-springboot && git checkout v0.1.47-20260926
# データベース接続はリポジトリ内の resources 設定ファイルで実際の環境に合わせて調整します
mvn clean package
mvn spring-boot:run
# 単一のリストファイルを実行：Java リストはケースリポジトリの実コード抜粋です。src/main/java の対応するパッケージパスに戻し、プロジェクトとともにコンパイル・実行します
mvn compile
# プロジェクト付属のテストを実行
mvn test
```

### ディレクトリ構造

```
src/
├── 代码清单1-* … 代码清单55-*   # 第 1-55 章、合計 535 個のリストファイル（命名は「代码清单N-M_ 描述.扩展名」）
└── extracted_code_manifest.json   # 全リストのインデックス（title/lang/chapter_file/line/extracted_file/source）
```
