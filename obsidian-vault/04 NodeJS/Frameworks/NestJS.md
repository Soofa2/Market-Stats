---
tags:
  - nodejs
  - nestjs
  - framework
  - learning
created: 2026-05-20
---

# NestJS

> **Enterprise-grade Node.js framework. Your primary backend tool.**

---

## Why NestJS over Express?

| Feature | Express | NestJS |
|---------|---------|--------|
| Architecture | Unopinionated | MVC + Modules + DI |
| TypeScript | Optional | Built-in |
| Dependency Injection | Manual | Built-in (@Injectable) |
| Testing | Manual setup | Jest integrated |
| Documentation | Minimal | Swagger/OpenAPI built-in |
| GraphQL | Manual | @nestjs/graphql |
| WebSockets | Manual | @nestjs/websockets |
| Job Market | "Node.js developer" | "NestJS developer" (higher salary) |

---

## Core Concepts

### Modules
```typescript
@Module({
  imports: [UsersModule],
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

### Controllers
```typescript
@Controller('users')
export class UsersController {
  constructor(private usersService: UsersService) {}

  @Get()
  findAll() { return this.usersService.findAll(); }

  @Post()
  create(@Body() dto: CreateUserDto) {
    return this.usersService.create(dto);
  }
}
```

### Services / Providers
```typescript
@Injectable()
export class UsersService {
  constructor(@InjectRepository(User) private repo: Repository<User>) {}

  async findAll(): Promise<User[]> {
    return this.repo.find();
  }
}
```

---

## Learning Path

1. Express basics first (understand routing, middleware)
2. NestJS modules + controllers
3. Services + dependency injection
4. DTOs + validation (class-validator)
5. Guards + authentication (JWT)
6. Interceptors + pipes
7. TypeORM / Prisma integration
8. Testing with Jest
9. Swagger documentation

---

## NestJS Project Structure

```
src/
├── modules/
│   ├── users/
│   │   ├── users.controller.ts
│   │   ├── users.service.ts
│   │   ├── users.module.ts
│   │   ├── dto/
│   │   └── entities/
│   └── auth/
├── common/
│   ├── guards/
│   ├── interceptors/
│   └── pipes/
├── config/
├── main.ts
└── app.module.ts
```

---

## Related

- [[TypeScript]] — Required for NestJS
- [[PostgreSQL]] — TypeORM integration
- [[Redis]] — Caching with NestJS
