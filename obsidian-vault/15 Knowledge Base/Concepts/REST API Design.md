---
tags:
  - concept
  - api
  - architecture
created: 2026-05-20
---

# REST API Design

> **Golden rules for building APIs that don't suck.**

---

## Principles

1. **Resources, not actions** — `/users` not `/getUsers`
2. **HTTP verbs map to CRUD** — GET, POST, PUT, PATCH, DELETE
3. **Stateless** — Each request contains all necessary info
4. **Consistent naming** — Plural nouns, lowercase, kebab-case
5. **Versioning** — `/api/v1/users`

---

## Status Codes

| Code | Meaning | When |
|------|---------|------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid input |
| 401 | Unauthorized | No auth / invalid token |
| 403 | Forbidden | No permission |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Duplicate, state conflict |
| 422 | Unprocessable | Validation failed |
| 429 | Too Many Requests | Rate limited |
| 500 | Internal Error | Server error |

---

## NestJS Implementation

```typescript
@Controller('users')
export class UsersController {
  constructor(private usersService: UsersService) {}

  @Get()
  findAll(@Query() query: PaginationDto) {
    return this.usersService.findAll(query);
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.findOne(id);
  }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }
}
```

---

## Common Mistakes

- Inconsistent naming (`/getUser`, `/users`, `/api/users`)
- Wrong status codes (returning 200 for errors)
- No pagination on list endpoints
- Exposing internal IDs when not needed
- No rate limiting
- No input validation

---

## Related

- [[NestJS]]
- [[System Design Fundamentals]]
