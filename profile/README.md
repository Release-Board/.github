# Release Board 🚀

> 백엔드 기술 스택의 릴리즈 노트를 자동 수집하여 한눈에 보여주는 대시보드

## What is RelBoard?

Spring, Kafka, React 등 백엔드 개발자가 매일 확인해야 하는 기술 스택의
**Breaking Changes, Security 패치, 새 기능**을 자동으로 수집하고,
AI 번역·인사이트 파이프라인을 통해 한국어로 제공합니다.

🔗 [relboard.cloud](https://www.relboard.cloud)

## Architecture

Crawler (Java) → Kafka → API Server (NestJS) → Frontend (Next.js)

## Repositories

| Repo | Description | Stack |
|------|-------------|-------|
| Relboard | 크롤러 | Java 21, Spring Boot, Kafka |
| Relboard-Service-ts | API 서버 | NestJS, Prisma, MySQL |
| Relboard-FE | 프론트엔드 | Next.js, TypeScript |
