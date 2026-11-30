<script setup lang="ts">
import { computed, ref } from 'vue'

type Language = 'en' | 'ru'

const language = ref<Language>('en')
const avatarFailed = ref(false)

const translations = {
  "en": {
    "summary": "Backend Engineer with ~5 years of commercial experience in Node.js / TypeScript / NestJS. I design and ship authentication, billing and data-processing services from scratch to production, and work with event-driven architecture (RabbitMQ, Kafka), zero-downtime data migrations and PostgreSQL / Redis performance optimization. Full-stack capable (Vue, Nuxt, Astro, React). Focused on reliability, predictable system behavior and long-term maintainability.",
    "experience": [
      {
        "company": "UI Rules",
        "role": "Backend Engineer (Contract)",
        "date": "February 2026 – August 2026 | Remote",
        "description": "SaaS platform for managing structured UI and design-system rules, served to web clients, a CLI and AI agents via MCP.",
        "stack": "Node.js, TypeScript, NestJS, PostgreSQL, Drizzle, Redis, Better Auth, Zod, Pino, Swagger/OpenAPI, Docker, PM2",
        "link": "https://github.com/AveryOn/ui-rules-platform",
        "groups": [
          {
            "title": "",
            "description": "",
            "bullets": [
              "Designed and built the platform's backend core from scratch: modular ports/adapters architecture, business logic separated from infrastructure, explicit module boundaries.",
              "Built a multi-tenant access model Organization -> Brand -> Project with ownership checks at every level; integrated Better Auth for sessions.",
              "Implemented scoped API keys for CLI, MCP and external clients: hashed storage, READ_ONLY / WRITABLE modes, revocation, usage metadata.",
              "Developed a deterministic ruleset pipeline: tree of groups and rules -> project overrides -> DFS traversal -> flat ordered output, identical for web, CLI, MCP and export.",
              "Implemented immutable versioned snapshots with SHA-256 hashing and JSON / Markdown export.",
              "Built an idempotent template seeding system with a CLI (apply / check / dry-run / diff).",
              "Extracted reusable building blocks: transaction layer, pagination, validation, unified error and response format, sanitized logging, Swagger contracts, reducing repetitive code when adding new modules."
            ]
          }
        ]
      },
      {
        "company": "YourGoods",
        "role": "Backend Engineer (Full-stack)",
        "date": "November 2024 – February 2026 | Remote",
        "description": "Product ecosystem with real users and payments: several interconnected services (authentication, billing, documents, analytics).",
        "stack": "Node.js, TypeScript, NestJS, Hono, Express, PostgreSQL, Redis, RabbitMQ, ClickHouse, Prisma, Drizzle, AWS S3, Vue, Nuxt, Astro, Pinia, Jest, Vitest",
        "link": null,
        "groups": [
          {
            "title": "",
            "description": "",
            "bullets": [
              "Evolved the centralized Auth Service that every company product depended on: sessions, access/refresh tokens, RBAC, SSO, rate limiting.",
              "Migrated the API from v1 -> v2 with zero downtime and full backward compatibility, coordinating the transition of dependent teams.",
              "Implemented cryptographic signing of server responses (private key on the backend, public-key verification on the frontend) to protect against data tampering.",
              "Designed a Billing Service from scratch for all company products: plans, recurring payments, payment tokens, YooKassa integration, foundation for multi-currency support.",
              "Moved real users' payment history from several product databases into Billing with zero downtime and no data loss.",
              "Introduced Redis caching: database load dropped by ~60% and Billing responses became ~3x faster.",
              "Eliminated critical data-integrity bugs by grouping related operations into atomic transactions.",
              "Built a PDF Service from scratch for asynchronous generation of receipts and documents via RabbitMQ; later adopted by other company products.",
              "Built event-driven communication between services via RabbitMQ (Auth, Billing, PDF, Analytics -> ClickHouse).",
              "Rewrote the auth frontend from Nuxt to Astro: key pages render ~10x faster (1 s -> 100 ms); moved state management from XState to Pinia with zero downtime.",
              "Covered payment flows with unit and integration tests on an isolated test database; set up frontend type generation from the OpenAPI schema."
            ]
          }
        ]
      },
      {
        "company": "Axas",
        "role": "Full-stack Engineer",
        "date": "December 2021 – November 2024 | Remote",
        "description": "Built client products from scratch to production: backend services, web interfaces, admin panels.",
        "stack": "Node.js, TypeScript, Express, Fastify, GraphQL, PostgreSQL, MongoDB, ClickHouse, Redis, Kafka, WebSocket, SSE, AWS (S3), NGINX, ELK, Docker, GitHub Actions, Vue, React",
        "link": null,
        "groups": [
          {
            "title": "All Portugal —platform for legalization and relocation to Portugal",
            "description": "Led the technical side from initial setup to production.",
            "bullets": [
              "Split the system into 5 services (Auth, Analytics, File, Messenger, Logger) communicating via Kafka events, with the Saga pattern for distributed transactions.",
              "Sped up PostgreSQL by ~40%: query analysis with EXPLAIN and indexes for frequent reads and filters.",
              "Set up centralized logging (ELK) and end-to-end request tracing by request ID across services; NGINX load balancing, file storage in S3, analytics in ClickHouse."
            ]
          },
          {
            "title": "CyberAdmin —operations automation for an esports club (iOS, Android, web)",
            "description": "",
            "bullets": [
              "Built the backend for all client apps and the web interface; the product is published on the App Store and Google Play.",
              "Found memory leaks by profiling the Node.js process; reduced load with memoization of heavy operations and Redis caching.",
              "Protected request handlers against timing attacks and stopped leaking technical details in errors; made the frontend build 3x faster (Webpack -> Vite)."
            ]
          },
          {
            "title": "IDropper —real-time monitoring of medical IV drip devices",
            "description": "Led development and managed 1 frontend developer.",
            "bullets": [
              "Took the product from scratch to production: DB schema designed for future migrations and scaling, real-time device state delivery via WebSocket.",
              "Implemented session-based authentication with access/refresh tokens and device ID, User-Agent and IP checks; granular RBAC.",
              "Ensured idempotent device registration using database transactions and vendor identifiers."
            ]
          }
        ]
      }
    ],
    "projects": [
      {
        "title": "Notification Preferences Service",
        "url": "https://github.com/AveryOn/notification-preferences-service",
        "stack": "Node.js, TypeScript, Express, PostgreSQL, Drizzle, Zod, Vitest, Testcontainers, Docker",
        "bullets": [
          "Backend service that decides whether a notification may be sent to a user (allow/deny with a reason) based on global policies, per-user channel preferences and timezone-aware quiet hours.",
          "Implemented idempotent write commands via Idempotency-Key (stored-response replay, conflict on a different payload, locking of concurrent execution) and a specificity-based policy engine where deny wins on ties.",
          "Modular ports/adapters architecture with a custom DI container, OpenAPI 3.1, request-ID logging, and integration tests against real PostgreSQL (Testcontainers)."
        ]
      },
      {
        "title": "agent-fix",
        "url": "https://github.com/AveryOn/agent-fix",
        "stack": "Node.js, TypeScript, OpenAI API, Zod, Docker",
        "bullets": [
          "Multi-agent system (Investigator -> Reproducer -> Implementer -> Reviewer) that turns a bug report into a verified fix: a patch is accepted only after a failing reproduction test passes together with tests, typecheck, lint and build in an isolated Docker container.",
          "LLM output is never treated as proof: strict schema validation, grounding against real files and workspace revisions, rollback, and a regression suite of eval cases."
        ]
      }
    ],
    "skills": [
      {
        "title": "Languages",
        "description": "TypeScript, JavaScript, SQL"
      },
      {
        "title": "Backend",
        "description": "Node.js, NestJS, Express, Fastify, Hono, REST, GraphQL, WebSocket, SSE"
      },
      {
        "title": "Databases",
        "description": "PostgreSQL, MongoDB, ClickHouse, Redis"
      },
      {
        "title": "ORM",
        "description": "Drizzle, Prisma, TypeORM, Sequelize, Mongoose"
      },
      {
        "title": "Messaging",
        "description": "RabbitMQ, Kafka"
      },
      {
        "title": "Infrastructure",
        "description": "Docker, Docker Compose, AWS (S3), NGINX, GitHub Actions, PM2, ELK"
      },
      {
        "title": "Testing",
        "description": "Jest, Vitest, Testcontainers"
      },
      {
        "title": "Frontend",
        "description": "Vue, Nuxt, Astro, React, Pinia"
      },
      {
        "title": "Architecture",
        "description": "Microservices, event-driven, Saga, hexagonal (ports/adapters), multi-tenant SaaS, idempotency, zero-downtime data migrations, performance optimization"
      }
    ],
    "status": "Status: Available immediately; B2B contractor (registered Independent Entrepreneur) or EOR (Deel, Remote); worldwide remote",
    "education": "Independent Technical Education in Software Engineering",
    "languages": [
      "English: fluent in reading documentation and writing; spoken at a working level, actively improving",
      "Russian: native"
    ],
    "labels": {
      "summary": "Summary",
      "experience": "Work experience",
      "projects": "Projects",
      "education": "Education",
      "skills": "Technical skills",
      "languages": "Languages",
      "architecture": "Architectural slice:",
      "stack": "Stack:"
    }
  },
  "ru": {
    "summary": "Backend Engineer с ~5 годами коммерческого опыта на Node.js / TypeScript / NestJS. Проектирую и довожу с нуля до production сервисы авторизации, биллинга и обработки данных; работаю с event-driven архитектурой (RabbitMQ, Kafka), миграциями данных без простоя и оптимизацией производительности PostgreSQL и Redis. Full-stack capable (Vue, Nuxt, Astro, React). Фокус на надёжности, предсказуемом поведении систем и долгосрочной поддерживаемости кода.",
    "experience": [
      {
        "company": "UI Rules",
        "role": "Backend Engineer (контракт)",
        "date": "Февраль 2026 – Август 2026 | Remote",
        "description": "SaaS-платформа для управления структурированными правилами UI и дизайн-системы, которые отдаются веб-клиентам, CLI и AI-агентам через MCP.",
        "stack": "Node.js, TypeScript, NestJS, PostgreSQL, Drizzle, Redis, Better Auth, Zod, Pino, Swagger/OpenAPI, Docker, PM2",
        "link": "https://github.com/AveryOn/ui-rules-platform",
        "groups": [
          {
            "title": "",
            "description": "",
            "bullets": [
              "С нуля спроектировал и реализовал backend-ядро платформы: модульная архитектура ports/adapters, бизнес-логика отделена от инфраструктуры, явные границы модулей.",
              "Построил multi-tenant модель доступа Organization -> Brand -> Project с проверкой владения на каждом уровне; интегрировал Better Auth для сессий.",
              "Реализовал scoped API keys для CLI, MCP и внешних клиентов: хранение в виде хеша, режимы READ_ONLY / WRITABLE, отзыв ключей, метаданные использования.",
              "Разработал детерминированный pipeline сборки ruleset: дерево групп и правил -> проектные переопределения -> DFS-обход -> плоский упорядоченный результат, одинаковый для web, CLI, MCP и экспорта.",
              "Реализовал неизменяемые версионированные снапшоты с SHA-256 и экспорт в JSON / Markdown.",
              "Создал идемпотентную систему сидинга шаблонов с CLI (apply / check / dry-run / diff).",
              "Вынес переиспользуемые компоненты: транзакционный слой, пагинация, валидация, единый формат ошибок и ответов, логирование с санитизацией, Swagger-контракты. Это сократило повторяющийся код при добавлении новых модулей."
            ]
          }
        ]
      },
      {
        "company": "YourGoods",
        "role": "Backend Engineer (Full-stack)",
        "date": "Ноябрь 2024 – Февраль 2026 | Remote",
        "description": "Продуктовая экосистема с реальными пользователями и платежами: несколько связанных сервисов (авторизация, биллинг, документы, аналитика).",
        "stack": "Node.js, TypeScript, NestJS, Hono, Express, PostgreSQL, Redis, RabbitMQ, ClickHouse, Prisma, Drizzle, AWS S3, Vue, Nuxt, Astro, Pinia, Jest, Vitest",
        "link": null,
        "groups": [
          {
            "title": "",
            "description": "",
            "bullets": [
              "Развивал централизованный Auth Service, от которого зависели все продукты компании: сессии, access/refresh токены, RBAC, SSO, rate limiting.",
              "Провёл миграцию API v1 -> v2 без простоя с сохранением обратной совместимости и координировал переход зависимых команд.",
              "Реализовал криптографическую подпись ответов сервера (закрытый ключ на backend, проверка открытым ключом на frontend) для защиты от подмены данных.",
              "С нуля спроектировал Billing Service для всех продуктов компании: тарифы, автоплатежи, платёжные токены, интеграция с YooKassa, основа для мультивалютности.",
              "Перенёс историю платежей реальных пользователей из нескольких продуктовых БД в Billing без простоя и потери данных.",
              "Внедрил Redis-кэширование: нагрузка на БД снизилась примерно на 60%, ответы Billing стали примерно в 3 раза быстрее.",
              "Устранил критические ошибки целостности данных, объединив связанные операции в атомарные транзакции.",
              "С нуля разработал PDF Service для асинхронной генерации чеков и документов через RabbitMQ; позже его подключили другие продукты компании.",
              "Построил event-driven взаимодействие сервисов через RabbitMQ (Auth, Billing, PDF, Analytics -> ClickHouse).",
              "Переписал frontend авторизации с Nuxt на Astro: рендер ключевых страниц примерно в 10 раз быстрее (1 с -> 100 мс); перевёл state management с XState на Pinia без простоя.",
              "Покрыл платёжные сценарии unit- и интеграционными тестами на изолированной тестовой БД; настроил генерацию типов frontend из OpenAPI-схемы."
            ]
          }
        ]
      },
      {
        "company": "Axas",
        "role": "Full-stack Engineer",
        "date": "Декабрь 2021 – Ноябрь 2024 | Remote",
        "description": "Разработка клиентских продуктов с нуля до production: backend-сервисы, веб-интерфейсы, админ-панели.",
        "stack": "Node.js, TypeScript, Express, Fastify, GraphQL, PostgreSQL, MongoDB, ClickHouse, Redis, Kafka, WebSocket, SSE, AWS (S3), NGINX, ELK, Docker, GitHub Actions, Vue, React",
        "link": null,
        "groups": [
          {
            "title": "All Portugal — платформа для легализации и переезда в Португалию",
            "description": "Руководил технической частью от старта до production.",
            "bullets": [
              "Разделил систему на 5 сервисов (Auth, Analytics, File, Messenger, Logger) с обменом событиями через Kafka и паттерном Saga для распределённых транзакций.",
              "Ускорил работу с PostgreSQL примерно на 40%: анализ запросов через EXPLAIN и индексы под частые чтения и фильтрацию.",
              "Настроил централизованное логирование (ELK) и сквозную трассировку запросов по request ID между сервисами; балансировка через NGINX, файлы в S3, аналитика в ClickHouse."
            ]
          },
          {
            "title": "CyberAdmin — автоматизация работы киберспортивного клуба (iOS, Android, web)",
            "description": "",
            "bullets": [
              "Разработал backend для всех клиентских приложений и веб-интерфейс; продукт опубликован в App Store и Google Play.",
              "Нашёл утечки памяти через профилирование Node.js; снизил нагрузку мемоизацией тяжёлых операций и кэшированием в Redis.",
              "Защитил обработчики от timing attacks и закрыл утечку технических деталей в ошибках; ускорил сборку frontend в 3 раза (Webpack -> Vite)."
            ]
          },
          {
            "title": "IDropper — мониторинг медицинских капельниц в реальном времени",
            "description": "Руководил разработкой, в команде был 1 frontend-разработчик.",
            "bullets": [
              "Довёл продукт с нуля до production: схема БД с расчётом на миграции и масштабирование, передача состояния устройств через WebSocket.",
              "Реализовал авторизацию на сессиях с access/refresh токенами и проверкой device ID, User-Agent и IP; гранулярный RBAC.",
              "Обеспечил идемпотентную регистрацию устройств через транзакции и вендорные идентификаторы."
            ]
          }
        ]
      }
    ],
    "projects": [
      {
        "title": "Notification Preferences Service",
        "url": "https://github.com/AveryOn/notification-preferences-service",
        "stack": "Node.js, TypeScript, Express, PostgreSQL, Drizzle, Zod, Vitest, Testcontainers, Docker",
        "bullets": [
          "Backend-сервис, который решает, можно ли отправить уведомление пользователю (allow/deny с причиной), с учётом глобальных политик, пользовательских настроек по каналам и quiet hours с учётом часового пояса.",
          "Реализовал идемпотентность команд изменения через Idempotency-Key (повтор сохранённого ответа, конфликт при другом payload, блокировка параллельного выполнения) и движок политик по специфичности, где при равенстве побеждает deny.",
          "Модульная архитектура ports/adapters с собственным DI-контейнером, OpenAPI 3.1, логирование с request ID, интеграционные тесты на реальном PostgreSQL (Testcontainers)."
        ]
      },
      {
        "title": "agent-fix",
        "url": "https://github.com/AveryOn/agent-fix",
        "stack": "Node.js, TypeScript, OpenAI API, Zod, Docker",
        "bullets": [
          "Мультиагентная система (Investigator -> Reproducer -> Implementer -> Reviewer), которая превращает баг-репорт в проверенный фикс: патч принимается только после того, как падающий тест воспроизведения проходит вместе с тестами, typecheck, lint и build в изолированном Docker-контейнере.",
          "Ответ LLM никогда не считается доказательством: строгая валидация схем, сверка с реальными файлами и ревизиями workspace, откат изменений, регрессионный набор eval-кейсов."
        ]
      }
    ],
    "skills": [
      {
        "title": "Языки",
        "description": "TypeScript, JavaScript, SQL"
      },
      {
        "title": "Backend",
        "description": "Node.js, NestJS, Express, Fastify, Hono, REST, GraphQL, WebSocket, SSE"
      },
      {
        "title": "Базы данных",
        "description": "PostgreSQL, MongoDB, ClickHouse, Redis"
      },
      {
        "title": "ORM",
        "description": "Drizzle, Prisma, TypeORM, Sequelize, Mongoose"
      },
      {
        "title": "Messaging",
        "description": "RabbitMQ, Kafka"
      },
      {
        "title": "Инфраструктура",
        "description": "Docker, Docker Compose, AWS (S3), NGINX, GitHub Actions, PM2, ELK"
      },
      {
        "title": "Тестирование",
        "description": "Jest, Vitest, Testcontainers"
      },
      {
        "title": "Frontend",
        "description": "Vue, Nuxt, Astro, React, Pinia"
      },
      {
        "title": "Архитектура",
        "description": "микросервисы, event-driven, Saga, hexagonal (ports/adapters), multi-tenant SaaS, идемпотентность, миграции данных без простоя, оптимизация производительности"
      }
    ],
    "status": "Статус: готов приступить сразу; B2B-контракт (зарегистрированный ИП) или EOR (Deel, Remote); удалённая работа по всему миру",
    "education": "Самостоятельное техническое образование в области Software Engineering",
    "languages": [
      "Английский: свободно читаю документацию и пишу; разговорный — рабочий уровень, активно развиваю",
      "Русский: родной"
    ],
    "labels": {
      "summary": "Summary",
      "experience": "Опыт работы",
      "projects": "Проекты",
      "education": "Образование",
      "skills": "Навыки",
      "languages": "Языки",
      "architecture": "Архитектурный срез:",
      "stack": "Stack:"
    }
  }
}

const content = computed(() => translations[language.value])
</script>

<template>
  <section class="mx-auto w-full max-w-[1420px] py-12">
    <article class="resume-card" :lang="language">
      <button class="resume-language" type="button"
        :aria-label="language === 'en' ? 'Switch to Russian' : 'Переключить на английский'"
        @click="language = language === 'en' ? 'ru' : 'en'">
        {{ language === 'en' ? 'EN / RU' : 'RU / EN' }}
      </button>
      <div class="resume-card__accent"></div>

      <header class="resume-card__hero">
        <div>
          <p class="resume-card__eyebrow">
            Backend Engineer
          </p>

          <h1 class="resume-card__title">Vladislav Everi</h1>

          <p class="resume-card__subtitle">Software Engineer</p>
          <p class="resume-section__body">{{ content.status }}</p>
        </div>

        <!-- CONTACTS -->
        <div class="resume-card__contacts">
          <div>
            <span>M</span>
            <a href="mailto:averyvladislav00@gmail.com">averyvladislav00@gmail.com</a>
          </div>

          <div>
            <span>G</span>
            <a href="https://github.com/AveryOn" target="_blank" rel="noreferrer">
              github.com/AveryOn
            </a>
          </div>

          <div>
            <span>L</span>
            <a href="https://www.linkedin.com/in/vladislav-everi-a3b0143a5" target="_blank" rel="noreferrer">
              LinkedIn
            </a>
          </div>

          <div>
            <span>P</span>
            <p>Remote (UTC+4)</p>
          </div>
        </div>
      </header>

      <div class="resume-card__grid">
        <main class="resume-card__content">
          <section class="resume-section">
            <h2 class="resume-section__title">{{ content.labels.summary }}</h2>
            <div class="resume-section__body resume-section__body--bordered">
              <p>{{ content.summary }}</p>
            </div>
          </section>

          <section class="resume-section">
            <h2 class="resume-section__title">{{ content.labels.experience }}</h2>
            <article v-for="job in content.experience" :key="job.company" class="experience-item">
              <div class="experience-item__header">
                <h3>{{ job.company }}</h3>
                <p>{{ job.role }}</p>
                <p>{{ job.date }}</p>
              </div>
              <div class="resume-details">
                <p v-if="job.link">
                  {{ content.labels.architecture }}
                  <a :href="job.link" target="_blank" rel="noopener noreferrer">{{ job.link.replace('https://', '')
                    }}</a>
                </p>
                <p>{{ job.description }}</p>
                <p><strong>{{ content.labels.stack }}</strong> {{ job.stack }}</p>
              </div>
              <div v-for="(group, index) in job.groups" :key="index" class="resume-group">
                <h4 v-if="group.title">{{ group.title }}</h4>
                <p v-if="group.description" class="resume-group__description">{{ group.description }}</p>
                <ul>
                  <li v-for="bullet in group.bullets" :key="bullet">{{ bullet }}</li>
                </ul>
              </div>
            </article>
          </section>

          <section class="resume-section">
            <h2 class="resume-section__title">{{ content.labels.projects }}</h2>
            <div class="project-list">
              <article v-for="project in content.projects" :key="project.title" class="project-item experience-item">
                <h3>{{ project.title }}</h3>
                <div class="resume-details">
                  <p><a :href="project.url" target="_blank" rel="noopener noreferrer">{{ project.url.replace('https://',
                    '') }}</a></p>
                  <p><strong>{{ content.labels.stack }}</strong> {{ project.stack }}</p>
                </div>
                <ul>
                  <li v-for="bullet in project.bullets" :key="bullet">{{ bullet }}</li>
                </ul>
              </article>
            </div>
          </section>
        </main>

        <aside class="resume-card__sidebar">
          <div class="profile-photo">
            <img v-if="!avatarFailed" class="profile-photo__image" src="/images/IMG_5602.PNG" alt="Vladislav Everi"
              width="220" height="220" @error="avatarFailed = true" />
            <div v-else class="profile-photo__placeholder">EV</div>
          </div>
          <section class="resume-section">
            <h2 class="resume-section__title resume-section__title--line">{{ content.labels.education }}</h2>
            <div class="side-block">
              <p>{{ content.education }}</p>
            </div>
          </section>
          <section class="resume-section">
            <h2 class="resume-section__title resume-section__title--line">{{ content.labels.skills }}</h2>
            <div v-for="skill in content.skills" :key="skill.title" class="side-block resume-skill">
              <h3>{{ skill.title }}</h3>
              <p>{{ skill.description }}</p>
            </div>
          </section>
          <section class="resume-section">
            <h2 class="resume-section__title resume-section__title--line">{{ content.labels.languages }}</h2>
            <div class="side-block">
              <ul class="skill-list">
                <li v-for="item in content.languages" :key="item">{{ item }}</li>
              </ul>
            </div>
          </section>
        </aside>
      </div>
    </article>
  </section>
</template>

<style scoped>
.resume-language {
  position: absolute;
  top: 20px;
  right: 25px;
  padding: 8px 15px;
  border: 1px solid var(--resume-text-secondary);
  border-radius: 5px;
  background: transparent;
  color: var(--resume-text-secondary);
  font: inherit;
  font-size: 17px;
  cursor: pointer;
}

@media (max-width: 760px) {
  .profile-photo__image {
    width: 203px;
    height: 203px;
  }
}

.resume-card {
  position: relative;
  overflow: hidden;
  min-height: 1422px;
  padding: 81px 91px;

  --resume-text-primary: #20252c;
  --resume-text-secondary: #4b5563;
  --resume-accent: #8195aa;

  background-color: #ffffff;
  background-image:
    radial-gradient(ellipse at center,
      #d5dce3 0%,
      transparent 75%),
    radial-gradient(ellipse at center,
      #dcdfe3 0%,
      transparent 80%),
    radial-gradient(ellipse at center,
      #e1e5e9 0%,
      transparent 75%);

  background-size:
    180vw 140vh,
    150vw 180vh,
    200vw 160vh;

  background-repeat: no-repeat;
  background-attachment: fixed;

  animation: resume-gradient 90s ease-in-out infinite;
  color: var(--resume-text-primary);
}

.resume-card__accent {
  position: absolute;
  top: 112px;
  left: 0;
  width: 36px;
  height: 152px;
  background: var(--resume-accent);
}

.resume-card__hero {
  display: grid;
  grid-template-columns: minmax(0, 1fr) minmax(356px, 457px);
  gap: 71px;
  align-items: start;
  margin-bottom: 69px;
}

.resume-card__eyebrow {
  margin: 0 0 10px;
  font-family: var(--font-heading);
  font-size: 36px;
  font-weight: 400;
  letter-spacing: 0.01em;
  text-transform: uppercase;
}

.resume-card__title {
  margin: 0;
  font-family: var(--font-heading);
  font-size: clamp(53px, 6.35vw, 81px);
  font-weight: 800;
  line-height: 0.96;
  text-transform: uppercase;
}

.resume-card__subtitle {
  margin: 23px 0 0;
  font-family: var(--font-heading);
  font-size: 22px;
  font-weight: 700;
  letter-spacing: 0.2em;
  text-transform: uppercase;
}

.resume-card__contacts {
  display: grid;
  gap: 10px;
  padding-top: 10px;
  font-size: 18px;
  color: var(--resume-text-secondary);
}

.resume-card__contacts div {
  display: grid;
  grid-template-columns: 36px 1fr;
  gap: 15px;
  align-items: center;
}

.resume-card__contacts span {
  font-weight: 800;
}

.resume-card__contacts a,
.resume-card__contacts p {
  margin: 0;
  color: inherit;
  text-decoration: none;
  border-bottom: 1px solid rgba(129, 149, 170, 0.45);
}

.resume-card__grid {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 381px;
  gap: 91px;
}

.resume-card__content {
  display: grid;
  gap: 53px;
}

.resume-card__sidebar {
  display: grid;
  align-content: start;
  gap: 53px;
}

.resume-section {
  min-width: 0;
}

.resume-section__title {
  margin: 0 0 23px;
  font-family: var(--font-heading);
  font-size: 24px;
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
}

.resume-section__title::after {
  content: '';
  display: block;
  width: 279px;
  max-width: 100%;
  height: 1px;
  margin-top: 11px;
  background: rgba(129, 149, 170, 0.45);
}

.resume-section__title--line {
  display: flex;
  align-items: center;
  gap: 18px;
}

.resume-section__title--line::after {
  flex: 1;
  width: auto;
  margin-top: 0;
}

.resume-section__body {
  color: var(--resume-text-secondary);
  font-size: 19px;
  line-height: 1.48;
}

.resume-section__body--bordered {
  padding-left: 28px;
  border-left: 2px solid rgba(129, 149, 170, 0.45);
}

.resume-section__body p {
  margin: 0;
}

.experience-item {
  margin-bottom: 46px;
}

.experience-item:last-child {
  margin-bottom: 0;
}

.experience-item__header {
  margin-bottom: 18px;
}

.experience-item h3 {
  margin: 0;
  font-family: var(--font-heading);
  font-size: 22px;
  font-weight: 800;
  text-transform: uppercase;
}

.experience-item p {
  margin: 6px 0 0;
  color: var(--resume-text-secondary);
  font-size: 19px;
  font-weight: 700;
}

.experience-item ul,
.skill-list {
  margin: 0;
  padding-left: 23px;
}

.experience-item li,
.skill-list li {
  margin-bottom: 10px;
  color: var(--resume-text-secondary);
  font-size: 18px;
  line-height: 1.45;
}

.project-list {
  display: grid;
  gap: 18px;
}

.project-item h3 {
  margin: 0 0 5px;
  font-size: 19px;
  font-weight: 800;
}

.project-item p {
  margin: 0;
  color: var(--resume-text-secondary);
  font-size: 18px;
  line-height: 1.45;
}

.profile-photo {
  display: flex;
  justify-content: center;
  margin-bottom: 5px;
}

.profile-photo__image {
  width: 279px;
  height: 279px;
  object-fit: cover;
  border-radius: 50%;
  border: 2px dashed rgba(128, 128, 128, 0.637);
  padding: 3px;
}

.profile-photo__placeholder {
  display: grid;
  width: 279px;
  height: 279px;
  place-items: center;
  border-radius: 999px;
  background:
    linear-gradient(135deg, #f0f1f3, #e4ebf2);
  color: var(--resume-text-primary);
  font-family: var(--font-heading);
  font-size: 69px;
  font-weight: 900;
  letter-spacing: 0.08em;
}

.side-block h3 {
  margin: 0 0 13px;
  font-size: 19px;
  font-weight: 800;
}

.side-block p {
  margin: 0;
  color: var(--resume-text-secondary);
  font-size: 18px;
  line-height: 1.5;
}

@media (max-width: 1240px) {
  .resume-card {
    padding: 81px 36px 51px;
  }

  .resume-card__hero,
  .resume-card__grid {
    grid-template-columns: minmax(0, 1fr);
    gap: 51px;
    margin-left: 25px;
  }

  .resume-card__sidebar {
    order: -1;
  }

  .profile-photo {
    justify-content: flex-start;
  }
}

@media (max-width: 760px) {
  .resume-card {
    min-height: auto;
    padding: 81px 20px 41px;
  }

  .resume-card__hero,
  .resume-card__grid {
    margin-left: 0;
  }

  .resume-card__title {
    font-size: clamp(36px, 8vw, 53px);
    overflow-wrap: anywhere;
  }

  .resume-card__accent {
    display: none;
  }

  .resume-card__subtitle {
    letter-spacing: 0.25em;
  }

  .profile-photo__placeholder {
    width: 203px;
    height: 203px;
    font-size: 51px;
  }
}

.resume-details {
  margin-bottom: 18px;
  overflow-wrap: anywhere;
}

.resume-details p,
.experience-item .resume-group__description {
  font-size: 18px;
  font-weight: 400;
  line-height: 1.5;
  margin: 0 0 10px;
}

.resume-details a {
  color: inherit;
  text-decoration: underline;
}

.resume-group+.resume-group {
  margin-top: 25px;
}

.resume-group h4 {
  margin: 0 0 10px;
  font-size: 19px;
}

.resume-skill+.resume-skill {
  margin-top: 20px;
}

.side-block p {
  color: var(--resume-text-secondary);
}

.resume-card__contacts {
  overflow-wrap: anywhere;
}

@keyframes resume-gradient {

  0%,
  100% {
    background-position:
      -60vw -30vh,
      40vw 10vh,
      -20vw 50vh;
  }

  33% {
    background-position:
      10vw 20vh,
      -40vw -40vh,
      30vw -20vh;
  }

  66% {
    background-position:
      -20vw 40vh,
      20vw -20vh,
      -50vw -40vh;
  }
}

@media (prefers-reduced-motion: reduce) {
  .resume-card {
    animation: none;
    background-position: center;
  }
}
</style>
