# Spring Boot: de la introducción a la práctica de proyectos - Listados de código

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | [繁體中文](README.zh-TW.md) | [Deutsch](README.de.md) | Español

## Sobre este libro

«Spring Boot: de la introducción a la práctica de proyectos» es un libro práctico de desarrollo empresarial basado en Spring Boot 3.4.x y Java 21. Recorre desde mecanismos centrales como la autoconfiguración hasta una arquitectura multiinquilino de nivel de producción; su objetivo es que el lector no solo «sepa usar» Spring Boot, sino que también entienda «cuándo usarlo» y «por qué usarlo así», y sea capaz de entregar aplicaciones de nivel de producción.

El libro consta de 56 capítulos y dos proyectos completos de nivel de producción que lo recorren de principio a fin: un sistema de gestión de laboratorios de ingeniería de la construcción (Spring Boot 3.4.1 + PostgreSQL 18) y una plataforma SaaS de gestión unificada de identidades multiinquilino (Spring Boot 3.4.0 + PostgreSQL 18). Todo el código de los capítulos de casos está vinculado a proyectos reales y ejecutables; el recorrido va desde la inicialización del proyecto, el acceso a datos, las transacciones y las pruebas hasta la emisión de tokens OAuth, el aislamiento de datos multiinquilino y, por último, el despliegue en Kubernetes. Al terminar, podrás entregar de forma independiente un sistema completo de gestión de identidades SaaS. Si eres un desarrollador con uno o más años de experiencia en programación y estás familiarizado con Java y Spring MVC, este libro es para ti: ingenieros de backend que quieren mejorar su eficiencia de desarrollo con Spring Boot, desarrolladores independientes o miembros de equipos pequeños que necesitan recorrer solos todo el proceso, desde los requisitos hasta el despliegue, y aficionados a la tecnología interesados en las nuevas características de Spring Boot 3.x.

## Características del libro

**Primera: orientado por objetivos de aplicación.** Cada capítulo comienza dejando claro «qué podrás entregar al terminar este capítulo», y esos objetivos son entregables reales.

**Segunda: dos proyectos completos de nivel de producción.** Dos casos empresariales, el sistema de gestión de laboratorios de ingeniería de la construcción y el sistema SaaS de gestión unificada de identidades, recorren todo el libro. Los proyectos de caso tienen etiquetas (tags) congeladas: clona y ejecuta.

**Tercera: combinaciones prácticas de mecanismos de extensión.** Tablas comparativas y marcos de decisión te ayudan a formar el instinto de elegir «cuándo usarlo y por qué usarlo así», en lugar de memorizar prácticas recomendadas.

**Cuarta: una meta de nivel de producción.** Desde la autoconfiguración hasta la arquitectura multiinquilino y el despliegue en Kubernetes: al terminar la lectura serás capaz de entregar de forma independiente aplicaciones Spring Boot de nivel de producción.

## Repositorios de ejemplo

| Repositorio | Descripción |
| :--- | :--- |
| [lab-management-system-springboot](https://github.com/zcqiand/lab-management-system-springboot) @ v0.1.47-20260926 | Proyecto práctico de un sistema de gestión de laboratorios de ingeniería de la construcción basado en Java 21 / Spring Boot 3.4.1 / PostgreSQL 18; cubre módulos de negocio como muestras de inspección, catálogo de ítems de inspección y flujos de informes |
| [saas-identity-platform-springboot](https://github.com/zcqiand/saas-identity-platform-springboot) @ v0.2.34-20260926 | Proyecto práctico de una plataforma SaaS de gestión unificada de identidades multiinquilino basada en Java 21 / Spring Boot 3.4.0 / PostgreSQL 18; cubre multiinquilino, autenticación JWT, tokens OAuth e intercepción de auditoría |

> Los repositorios de ejemplo que lo acompañan son proyectos independientes y ejecutables, con etiquetas congeladas, pruebas completas y CI: clona y ejecuta.

## Sobre los listados de código

Todos los listados de código del libro están recopilados en este directorio y corresponden a los bloques de título «代码清单 N-M» (Listado N-M) del manuscrito.

### Entorno de ejecución

```bash
# Requisitos: JDK 21 + Maven 3.9+ (los repositorios de ejemplo son proyectos Spring Boot 3.4.x); además, una base de datos PostgreSQL 18
java -version
mvn -version
docker run --name pg18-book -e POSTGRES_PASSWORD=pg123456 -p 5432:5432 -d postgres:18
# Clona el repositorio de ejemplo, cambia a la etiqueta congelada, y compila e inicia (tomando como ejemplo el sistema de gestión de laboratorios)
git clone https://github.com/zcqiand/lab-management-system-springboot.git
cd lab-management-system-springboot && git checkout v0.1.47-20260926
# Ajusta la conexión a la base de datos según el archivo de configuración resources del repositorio a tu entorno real
mvn clean package
mvn spring-boot:run
# Ejecutar un solo listado: los listados Java son extractos de código real de los repositorios de ejemplo; colócalos en la ruta de paquete correspondiente dentro de src/main/java y compílalos y ejecútalos junto con el proyecto
mvn compile
# Ejecutar las pruebas incluidas en el proyecto
mvn test
```

### Estructura de directorios

```
src/
├── 代码清单1-* … 代码清单56-*   # Capítulos 1-56, 561 archivos de listado en total (nomenclatura 「代码清单N-M_ 描述.扩展名」, es decir, ListingN-M_description.ext)
└── extracted_code_manifest.json   # Índice de todos los listados (title/lang/chapter_file/line/extracted_file/source)
```
