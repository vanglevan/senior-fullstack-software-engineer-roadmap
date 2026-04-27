# Mini-Project Week 6: Fullstack Recipe Sharing App

**Days**: 44-46 (giữa Phase 5)
**Effort**: ~10 hours
**Skill check**: End-to-end auth, file upload, real-time, caching

## 🎯 Mục tiêu

Recipe sharing app: user post recipes với photos, comment, like real-time.

## 🌐 Features

1. **Auth**: register/login (JWT + refresh)
2. **Browse recipes**: feed with pagination
3. **Recipe detail**: ingredients, steps, photos, comments
4. **Create recipe**:
   - Title, description, ingredients, steps
   - Upload up to 5 photos
   - Tags (vegan, quick, dessert...)
5. **Like**: toggle like, count realtime
6. **Comment**: post comment, see new comments live (WebSocket)
7. **Search**: by title, tag
8. **My profile**: my recipes, my likes

## 📦 Tech

**Backend**:
- Spring Boot 4 + Security + JPA
- PostgreSQL 17 (recipes, users, comments, likes)
- Redis (cache top recipes, like counters)
- S3-compatible storage (MinIO) cho photos
- WebSocket STOMP cho realtime comments + likes
- Bucket4j rate limit
- OpenAPI

**Frontend**:
- Angular 21 + Signals + NgRx Signal Store
- Reactive Forms cho recipe builder (FormArray cho ingredients/steps)
- File drop upload với preview
- WebSocket STOMP client
- Tailwind

**Infra**:
- Docker Compose (api, postgres, redis, minio, ui)
- GitHub Actions CI

## 🏗️ Schema highlights

```sql
CREATE TABLE recipes (
    id UUID PRIMARY KEY,
    user_id UUID NOT NULL REFERENCES users(id),
    title VARCHAR(200) NOT NULL,
    description TEXT,
    ingredients JSONB NOT NULL,  -- [{name, amount, unit}]
    steps JSONB NOT NULL,        -- [{order, text, photo_url?}]
    tags VARCHAR(50)[] NOT NULL DEFAULT '{}',
    cover_photo_url VARCHAR(500),
    likes_count INT NOT NULL DEFAULT 0,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE recipe_likes (
    user_id UUID REFERENCES users(id),
    recipe_id UUID REFERENCES recipes(id),
    PRIMARY KEY (user_id, recipe_id)
);

CREATE TABLE comments (
    id UUID PRIMARY KEY,
    recipe_id UUID NOT NULL REFERENCES recipes(id),
    user_id UUID NOT NULL REFERENCES users(id),
    content TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

## 🧪 Realtime architecture

```
User A likes recipe → POST /api/v1/recipes/{id}/like
   → DB INSERT, increment likes_count
   → Publish to Redis pub/sub: "recipe.{id}.liked"
   → STOMP broker forwards to topic /topic/recipes/{id}
   → User B (subscribed) sees count update without refresh
```

Same pattern cho comments.

## 🔐 Security

- JWT Bearer trong Authorization header
- WebSocket: pass token in CONNECT frame, validate
- Upload: MIME check + size limit 5MB + virus scan (Tika)
- Path traversal protection
- Rate limit: post recipe 5/hour, comment 30/hour

## ✅ Acceptance criteria

- [ ] Full user journey works: register → create recipe with photos → like → comment
- [ ] Like count updates in realtime across browsers
- [ ] New comment appears in detail page without refresh
- [ ] Search returns relevant results, paginated
- [ ] Photo upload với progress + preview
- [ ] Mobile responsive
- [ ] Lighthouse Performance ≥ 80
- [ ] API P95 < 250ms (k6 test với 100 RPS)
- [ ] Tests:
  - [ ] Backend: unit + integration ≥ 75%
  - [ ] Frontend: component + 2-3 E2E flows
- [ ] Docker Compose `up` và app accessible

## 🔴 Stretch

- [ ] Save/favorite recipes
- [ ] Follow other users (feed personalized)
- [ ] Recipe ratings (5 stars)
- [ ] Print-friendly recipe view
- [ ] Image resize / thumbnails
- [ ] Email notification on comment
- [ ] AI recipe suggestion based on ingredients in fridge (use Anthropic API in Artifact!)

## 🤖 AI Pair task

- API contract first (OpenAPI yaml) trước khi code
- Generate types FE từ OpenAPI (openapi-generator)
- AI write k6 load tests từ traffic patterns
- AI review WebSocket flow for race conditions

## 📤 Submission

Deploy to Fly.io / Railway / Render.
- Public URL
- Demo accounts (alice@demo / bob@demo, password DemoPass123!)
- Repo monorepo (or 2 repos linked)
- README + ARCHITECTURE.md + RETRO.md
- 5-min demo video
