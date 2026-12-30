# Spring Boot: From Getting Started to Production Projects - Code Listings

## 📖 Buy the Book · 购买本书

This repository is the companion code for the book. All editions & purchase links: **[https://author.xiangru.uk/books/spring-boot](https://author.xiangru.uk/books/spring-boot)**

- Kindle (English): https://www.amazon.com/dp/B0HTRWW4MD
- Kindle (日本語): https://www.amazon.co.jp/dp/B0HV1FYV69
- Kindle（繁體中文）: https://www.amazon.com/dp/B0H3Y8YPWK
- Paperback (English): https://www.amazon.com/dp/B0HT7YKRNQ
- Paperback (日本語): https://www.amazon.co.jp/dp/B0HT8N9ZJL

English | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | [Español](README.es.md)

## About This Book

*Spring Boot: From Getting Started to Production Projects* is a hands-on enterprise development book based on Spring Boot 3.4.x and Java 21. It runs from core mechanisms such as auto-configuration all the way to production-grade multi-tenant architecture, aiming to help readers not only "know how to use" Spring Boot but also understand "when to use it" and "why use it this way", and to be able to deliver production-grade applications.

The book has 56 chapters and runs two complete production-grade projects throughout: a construction engineering laboratory management system (Spring Boot 3.4.1 + PostgreSQL 18) and a SaaS multi-tenant unified identity management platform (Spring Boot 3.4.0 + PostgreSQL 18). All case-chapter code is bound to real, runnable projects; the path goes from project initialization, data access, transactions, and testing, on to OAuth token issuance and multi-tenant data isolation, and finally to Kubernetes deployment. After finishing the book, you will be able to independently deliver a complete SaaS identity management system. If you are a developer with one or more years of programming experience who is familiar with Java and Spring MVC, this book is for you: backend engineers who want to use Spring Boot to improve development efficiency, independent developers or members of small teams who need to carry the whole process from requirements to deployment on their own, and technology enthusiasts interested in the new features of Spring Boot 3.x.

## What Makes This Book Different

**First, driven by application goals.** Every chapter opens by stating "what you can deliver after finishing this chapter", and those goals are all real deliverables.

**Second, two complete production-grade projects.** Two enterprise-grade cases — the construction engineering laboratory management system and the SaaS unified identity management system — run throughout the book. The case projects have frozen tags: clone and run.

**Third, practical combinations of extension mechanisms.** Comparison tables and decision frameworks help you build the instinct for "when to use it and why use it this way", instead of memorizing best practices.

**Fourth, a production-grade finish line.** From auto-configuration all the way to multi-tenant architecture and Kubernetes deployment — by the end, you will be able to independently deliver production-grade Spring Boot applications.

## Case Repositories

| Repository | Description |
| :--- | :--- |
| [lab-management-system-springboot](https://github.com/zcqiand/lab-management-system-springboot) @ v0.1.47-20260926 | A hands-on construction engineering laboratory management system built on Java 21 / Spring Boot 3.4.1 / PostgreSQL 18, covering business modules such as inspection samples, test item catalogs, and report workflows |
| [saas-identity-platform-springboot](https://github.com/zcqiand/saas-identity-platform-springboot) @ v0.2.34-20260926 | A hands-on SaaS multi-tenant unified identity management platform built on Java 21 / Spring Boot 3.4.0 / PostgreSQL 18, covering multi-tenancy, JWT authentication, OAuth tokens, and audit interception |

> The companion case repositories are standalone runnable projects with frozen tags and complete tests and CI: clone and run.

## About the Code Listings

All code listings from the book are collected in this directory, corresponding to the "代码清单 N-M" (Listing N-M) caption blocks in the manuscript.

### Environment

```bash
# Requirements: JDK 21 + Maven 3.9+ (the case repositories are Spring Boot 3.4.x projects), plus a PostgreSQL 18 database
java -version
mvn -version
docker run --name pg18-book -e POSTGRES_PASSWORD=pg123456 -p 5432:5432 -d postgres:18
# Clone a case repository, check out the frozen tag, then build and start it (using the laboratory management system as an example)
git clone https://github.com/zcqiand/lab-management-system-springboot.git
cd lab-management-system-springboot && git checkout v0.1.47-20260926
# Adjust the database connection to your actual environment in the repository's resources configuration file
mvn clean package
mvn spring-boot:run
# Running a single listing: Java listings are excerpts from real case-repo code; put them back under the matching package path in src/main/java and compile and run them with the project
mvn compile
# Run the project's built-in tests
mvn test
```

### Directory Structure

```
src/
├── 代码清单1-* … 代码清单55-*   # Chapters 1-55, 535 listing files in total (named 「代码清单N-M_ 描述.扩展名」, i.e. ListingN-M_description.ext)
└── extracted_code_manifest.json   # Index of all listings (title/lang/chapter_file/line/extracted_file/source)
```
