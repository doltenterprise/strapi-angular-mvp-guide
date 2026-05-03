# Complete Technical Guide: Building a Strapi MVP with Angular + Node.js + Material Design 3

**Date:** May 3, 2026  
**Version:** 1.0  
**Last Updated:** 2026-05-03

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Architecture Overview](#architecture-overview)
3. [Tech Stack & Dependencies](#tech-stack--dependencies)
4. [Phase 1: Backend Setup (Strapi + Node.js)](#phase-1-backend-setup-strapi--nodejs)
5. [Phase 2: Frontend Setup (Angular + Material Design 3)](#phase-2-frontend-setup-angular--material-design-3)
6. [Phase 3: Integration & API Communication](#phase-3-integration--api-communication)
7. [Phase 4: Authentication & Authorization](#phase-4-authentication--authorization)
8. [Phase 5: Database & Content Modeling](#phase-5-database--content-modeling)
9. [Phase 6: Advanced Features](#phase-6-advanced-features)
10. [Deployment & DevOps](#deployment--devops)
11. [Performance Optimization](#performance-optimization)
12. [Testing Strategy](#testing-strategy)
13. [Troubleshooting Guide](#troubleshooting-guide)

---

## Executive Summary

This document provides a **complete, production-ready blueprint** for building a minimal viable product (MVP) using:

- **Strapi v5** - Headless CMS for content management
- **Node.js 20+** - JavaScript runtime
- **Angular 18+** - Modern frontend framework
- **Material Design 3** - Google's latest design system
- **PostgreSQL** - Robust relational database
- **Docker** - Containerization & deployment

### Scope

This MVP includes:
- ✅ Content management system (CMS)
- ✅ REST API with JWT authentication
- ✅ Modern Angular UI with Material Design 3
- ✅ Role-based access control (RBAC)
- ✅ Real-time notifications
- ✅ Docker containerization
- ✅ Production deployment ready

### Timeline

- **Phase 1 (Backend):** 2-3 days
- **Phase 2 (Frontend):** 3-4 days
- **Phase 3-5 (Integration):** 2-3 days
- **Phase 6 (Polish):** 1-2 days
- **Total:** 8-12 days for production-ready MVP

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────┐
│                    Client Layer                          │
│  ┌─────────────────────────────────────────────────┐    │
│  │     Angular 18 + Material Design 3              │    │
│  │  ├── Smart Components (Containers)             │    │
│  │  ├── Dumb Components (Presentational)          │    │
│  │  ├── Services (API, State Management)          │    │
│  │  └── Interceptors (Auth, Error Handling)       │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
                          ↓ HTTPS
┌─────────────────────────────────────────────────────────┐
│                   API Layer (Gateway)                    │
│  ┌─────────────────────────────────────────────────┐    │
│  │   CORS Middleware | Rate Limiting | Auth        │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│              Strapi Backend (Node.js)                    │
│  ┌─────────────────────────────────────────────────┐    │
│  │  Routes → Middlewares → Controllers → Services │    │
│  │                                                 │    │
│  │  ├── Content Types                            │    │
│  │  ├── Authentication (JWT)                     │    │
│  │  ├── Authorization (RBAC)                     │    │
│  │  ├── File Upload                              │    │
│  │  └── Webhooks                                 │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│                   Data Layer                             │
│  ┌─────────────────────────────────────────────────┐    │
│  │     PostgreSQL Database                         │    │
│  │  ├── Content Collections                       │    │
│  │  ├── User & Permissions                        │    │
│  │  └── Media Library                             │    │
│  └─────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────┘
```

---

## Tech Stack & Dependencies

### Backend Dependencies

| Package | Version | Purpose |
|---------|---------|----------|
| `@strapi/strapi` | ^5.0.0 | Core CMS |
| `@strapi/plugin-users-permissions` | ^5.0.0 | Authentication |
| `postgres` | ^16.0 | Database Driver |
| `koa` | ^2.14.0 | Web Framework |
| `jsonwebtoken` | ^9.1.0 | JWT Token |
| `bcryptjs` | ^2.4.3 | Password Hashing |
| `dotenv` | ^16.6.1 | Environment Config |

### Frontend Dependencies

| Package | Version | Purpose |
|---------|---------|----------|
| `@angular/core` | ^18.0.0 | Framework Core |
| `@angular/material` | ^18.0.0 | Material Design 3 |
| `@angular/cdk` | ^18.0.0 | Component Dev Kit |
| `rxjs` | ^7.8.0 | Reactive Programming |
| `@ngrx/store` | ^17.0.0 | State Management |
| `typescript` | ^5.4.0 | Language |

---

## Phase 1: Backend Setup (Strapi + Node.js)

### 1.1 Initialize Strapi Project

```bash
# Create new Strapi project
npx create-strapi@latest my-strapi-cms --quickstart

# Navigate to project
cd my-strapi-cms

# Install dependencies
npm install
```

### 1.2 Configure Environment Variables

Create `.env` file:

```bash
# Application
NODE_ENV=development
HOST=0.0.0.0
PORT=1337
APP_KEYS=your_random_secret_key_1,your_random_secret_key_2
API_TOKEN_SALT=your_random_api_token_salt
ADMIN_JWT_SECRET=your_random_admin_jwt_secret
JWT_SECRET=your_random_jwt_secret

# Database
DATABASE_CLIENT=postgres
DATABASE_HOST=localhost
DATABASE_PORT=5432
DATABASE_NAME=strapi_mvp
DATABASE_USERNAME=strapi_user
DATABASE_PASSWORD=secure_password_123

# CORS Configuration
CORS_ORIGIN=http://localhost:4200
```

### 1.3 Database Configuration

**File: `config/database.js`**

```javascript
module.exports = ({ env }) => ({
  connection: {
    client: 'postgres',
    connection: {
      host: env('DATABASE_HOST', 'localhost'),
      port: env.int('DATABASE_PORT', 5432),
      database: env('DATABASE_NAME', 'strapi_mvp'),
      user: env('DATABASE_USERNAME', 'strapi_user'),
      password: env('DATABASE_PASSWORD', ''),
      ssl: env.bool('DATABASE_SSL', false),
    },
    debug: false,
  },
});
```

### 1.4 Create Content Types

**Articles Content Type:**

```json
{
  "kind": "collectionType",
  "collectionName": "articles",
  "info": {
    "singularName": "article",
    "pluralName": "articles",
    "displayName": "Articles"
  },
  "attributes": {
    "title": {
      "type": "string",
      "required": true,
      "unique": true
    },
    "slug": {
      "type": "uid",
      "targetField": "title",
      "required": true
    },
    "description": {
      "type": "richtext",
      "required": true
    },
    "content": {
      "type": "richtext",
      "required": true
    },
    "image": {
      "type": "media",
      "allowedTypes": ["images"]
    },
    "publishedAt": {
      "type": "datetime"
    }
  }
}
```

### 1.5 Start Backend

```bash
npm run develop
```

Backend runs on `http://localhost:1337`

---

## Phase 2: Frontend Setup (Angular + Material Design 3)

### 2.1 Create Angular Project

```bash
# Install Angular CLI
npm install -g @angular/cli@18

# Create new project
ng new strapi-angular-app --routing --style=scss

# Navigate to project
cd strapi-angular-app

# Add Angular Material
ng add @angular/material
```

### 2.2 Environment Configuration

**File: `src/environments/environment.ts`**

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:1337/api',
  jwtTokenKey: 'strapi_jwt_token',
  pageSize: 10,
};
```

### 2.3 HTTP Interceptor for JWT

**File: `src/app/core/interceptors/auth.interceptor.ts`**

```typescript
import { Injectable } from '@angular/core';
import { HttpInterceptor, HttpRequest, HttpHandler, HttpEvent } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../../environments/environment';

@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const token = localStorage.getItem(environment.jwtTokenKey);

    if (token) {
      req = req.clone({
        setHeaders: {
          Authorization: `Bearer ${token}`,
        },
      });
    }

    return next.handle(req);
  }
}
```

### 2.4 Core Services

**File: `src/app/core/services/auth.service.ts`**

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, BehaviorSubject } from 'rxjs';
import { tap } from 'rxjs/operators';
import { environment } from '../environments/environment';

@Injectable({
  providedIn: 'root',
})
export class AuthService {
  private currentUserSubject = new BehaviorSubject<any>(null);
  public currentUser$ = this.currentUserSubject.asObservable();

  constructor(private http: HttpClient) {}

  login(credentials: any): Observable<any> {
    return this.http
      .post(`${environment.apiUrl}/auth/local`, credentials)
      .pipe(
        tap((response: any) => {
          localStorage.setItem(environment.jwtTokenKey, response.jwt);
          this.currentUserSubject.next(response.user);
        })
      );
  }

  logout(): void {
    localStorage.removeItem(environment.jwtTokenKey);
    this.currentUserSubject.next(null);
  }
}
```

### 2.5 Start Frontend

```bash
ng serve
```

Frontend runs on `http://localhost:4200`

---

## Phase 3: Integration & API Communication

### 3.1 Article Service

**File: `src/app/core/services/article.service.ts`**

```typescript
import { Injectable } from '@angular/core';
import { HttpClient, HttpParams } from '@angular/common/http';
import { Observable } from 'rxjs';
import { environment } from '../environments/environment';

@Injectable({
  providedIn: 'root',
})
export class ArticleService {
  private apiUrl = `${environment.apiUrl}/articles`;

  constructor(private http: HttpClient) {}

  getArticles(page: number = 1, pageSize: number = 10): Observable<any> {
    let params = new HttpParams()
      .set('pagination[page]', page.toString())
      .set('pagination[pageSize]', pageSize.toString())
      .set('populate', '*');

    return this.http.get<any>(this.apiUrl, { params });
  }

  getArticleById(id: string): Observable<any> {
    return this.http.get<any>(`${this.apiUrl}/${id}?populate=*`);
  }

  createArticle(article: any): Observable<any> {
    return this.http.post<any>(this.apiUrl, { data: article });
  }

  updateArticle(id: string, article: any): Observable<any> {
    return this.http.put<any>(`${this.apiUrl}/${id}`, { data: article });
  }

  deleteArticle(id: string): Observable<any> {
    return this.http.delete<any>(`${this.apiUrl}/${id}`);
  }
}
```

---

## Phase 4: Authentication & Authorization

### 4.1 Auth Guard

**File: `src/app/core/guards/auth.guard.ts`**

```typescript
import { Injectable } from '@angular/core';
import { CanActivate, Router } from '@angular/router';
import { AuthService } from '../services/auth.service';

@Injectable({
  providedIn: 'root',
})
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (localStorage.getItem('strapi_jwt_token')) {
      return true;
    }

    this.router.navigate(['/auth/login']);
    return false;
  }
}
```

---

## Phase 5: Database & Content Modeling

### 5.1 PostgreSQL Docker Setup

**File: `docker-compose.yml`**

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: strapi_user
      POSTGRES_PASSWORD: secure_password_123
      POSTGRES_DB: strapi_mvp
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

---

## Phase 6: Advanced Features

### 6.1 File Upload

**File: `src/app/features/admin/components/file-upload/file-upload.component.ts`**

```typescript
import { Component, EventEmitter, Output } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { environment } from 'src/environments/environment';

@Component({
  selector: 'app-file-upload',
  templateUrl: './file-upload.component.html',
})
export class FileUploadComponent {
  @Output() fileUploaded = new EventEmitter<any>();
  isUploading = false;

  constructor(private http: HttpClient) {}

  uploadFile(event: Event): void {
    const input = event.target as HTMLInputElement;
    const files = input.files;

    if (!files) return;

    const formData = new FormData();
    formData.append('files', files[0]);

    this.isUploading = true;

    this.http.post(`${environment.apiUrl}/upload`, formData).subscribe({
      next: (response: any) => {
        this.fileUploaded.emit(response[0]);
        this.isUploading = false;
      },
      error: () => {
        this.isUploading = false;
      },
    });
  }
}
```

---

## Deployment & DevOps

### Production Docker Compose

**File: `docker-compose.prod.yml`**

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: always

  strapi:
    build:
      context: ./backend
      dockerfile: Dockerfile
    environment:
      NODE_ENV: production
      DATABASE_HOST: postgres
      DATABASE_NAME: ${DB_NAME}
      DATABASE_USERNAME: ${DB_USER}
      DATABASE_PASSWORD: ${DB_PASSWORD}
    ports:
      - "1337:1337"
    depends_on:
      - postgres
    restart: always

  angular:
    build:
      context: ./frontend
      dockerfile: Dockerfile.prod
    ports:
      - "80:80"
    restart: always

volumes:
  postgres_data:
```

---

## Performance Optimization

### Database Query Optimization

```typescript
// ✅ Good: Single query with populate
const articles = await strapi.entityService.findMany('api::article.article', {
  populate: ['author', 'category', 'image'],
  pagination: { page: 1, pageSize: 10 },
});

// ❌ Bad: Multiple queries (N+1 problem)
const articles = await strapi.entityService.findMany('api::article.article');
for (const article of articles) {
  article.author = await strapi.entityService.findOne('plugin::users-permissions.user', article.authorId);
}
```

---

## Testing Strategy

### Backend Unit Test

```typescript
describe('ArticleService', () => {
  it('should create an article', async () => {
    const article = await strapi.entityService.create('api::article.article', {
      data: {
        title: 'Test Article',
        slug: 'test-article',
        description: 'Test',
        content: 'Content',
      },
    });

    expect(article).toHaveProperty('id');
  });
});
```

---

## Troubleshooting Guide

### CORS Error

**Problem:** `Access to XMLHttpRequest blocked by CORS policy`

**Solution:**
```javascript
// config/middlewares.js
{
  name: 'strapi::cors',
  config: {
    origin: ['http://localhost:4200', 'https://yourdomain.com'],
    credentials: true,
  },
}
```

### Database Connection Failed

**Problem:** `Error: connect ECONNREFUSED`

**Solution:**
```bash
docker-compose up -d postgres
docker ps
```

---

## References

- [Strapi Docs](https://docs.strapi.io)
- [Angular Docs](https://angular.io)
- [Material Design 3](https://m3.material.io)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [Docker Docs](https://docs.docker.com)

---

**Version:** 1.0 | **Last Updated:** May 3, 2026
