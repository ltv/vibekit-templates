---
name: nestjs-best-practices
description: NestJS framework best practices including dependency injection, modules, decorators, microservices, and testing. Use when building or reviewing NestJS applications.
tech_tag: nestjs
ide_target: all
category: skill
license: MIT
metadata:
  author: vibekits
  version: "1.0.0"
---

# NestJS Best Practices

Comprehensive guide for building scalable, maintainable NestJS applications with TypeScript, dependency injection, and modular architecture.

## When to Apply

Reference these guidelines when:
- Building new NestJS applications
- Implementing modules, controllers, services
- Setting up dependency injection
- Building microservices or GraphQL APIs
- Writing tests for NestJS applications

## Rule Categories by Priority

| Priority | Category | Impact | Prefix |
|----------|----------|--------|--------|
| 1 | Dependency Injection | CRITICAL | `di-` |
| 2 | Module Organization | HIGH | `module-` |
| 3 | Controller Patterns | HIGH | `controller-` |
| 4 | Service Layer | HIGH | `service-` |
| 5 | Validation & DTOs | MEDIUM | `dto-` |
| 6 | Exception Handling | MEDIUM | `exception-` |
| 7 | Testing | MEDIUM | `testing-` |

## Quick Reference

### 1. Dependency Injection (CRITICAL)
- `di-constructor-injection` - Use constructor injection for dependencies
- `di-provider-scope` - Understand provider scopes (singleton, request, transient)
- `di-custom-providers` - Use custom providers for complex scenarios

### 2. Module Organization (HIGH)
- `module-feature-modules` - Organize by feature, not by layer
- `module-shared-module` - Create shared modules for common functionality
- `module-dynamic-modules` - Use dynamic modules for configuration

### 3. Controller Patterns (HIGH)
- `controller-route-decorators` - Use proper HTTP method decorators
- `controller-validation-pipe` - Apply ValidationPipe for request validation
- `controller-response-interceptor` - Use interceptors for response transformation

### 4. Service Layer (HIGH)
- `service-single-responsibility` - Each service has single responsibility
- `service-repository-pattern` - Separate data access logic
- `service-transaction-management` - Handle database transactions properly

### 5. Validation & DTOs (MEDIUM)
- `dto-class-validator` - Use class-validator for DTO validation
- `dto-class-transformer` - Transform plain objects to class instances
- `dto-separate-dtos` - Separate DTOs for create, update, response

### 6. Exception Handling (MEDIUM)
- `exception-http-exceptions` - Use built-in HTTP exceptions
- `exception-filters` - Create custom exception filters
- `exception-logging` - Log exceptions properly

### 7. Testing (MEDIUM)
- `testing-unit-tests` - Write unit tests for services
- `testing-e2e-tests` - Write E2E tests for controllers
- `testing-mocking` - Mock dependencies properly

## How to Use

Read individual rule files for detailed explanations:

```
rules/di-constructor-injection.md
rules/module-feature-modules.md
rules/controller-validation-pipe.md
```

Each rule contains:
- Impact level and description
- Incorrect vs Correct code examples
- Best practices and anti-patterns
- References to official documentation

## NestJS Fundamentals

### Module Structure

```typescript
@Module({
  imports: [TypeOrmModule.forFeature([User])],
  controllers: [UserController],
  providers: [UserService],
  exports: [UserService], // Export for other modules
})
export class UserModule {}
```

### Dependency Injection

```typescript
@Injectable()
export class UserService {
  constructor(
    @InjectRepository(User)
    private userRepository: Repository<User>,
    private configService: ConfigService,
  ) {}
}
```

### Controller Pattern

```typescript
@Controller('users')
export class UserController {
  constructor(private readonly userService: UserService) {}

  @Get()
  @UseGuards(AuthGuard)
  async findAll(): Promise<User[]> {
    return this.userService.findAll();
  }

  @Post()
  @UsePipes(new ValidationPipe())
  async create(@Body() createUserDto: CreateUserDto): Promise<User> {
    return this.userService.create(createUserDto);
  }
}
```

### Exception Handling

```typescript
@Injectable()
export class UserService {
  async findOne(id: string): Promise<User> {
    const user = await this.userRepository.findOne({ where: { id } });
    if (!user) {
      throw new NotFoundException(`User with ID ${id} not found`);
    }
    return user;
  }
}
```

## Architecture Checklist

- [ ] Feature-based module organization
- [ ] Constructor-based dependency injection
- [ ] DTOs with class-validator
- [ ] Proper exception handling
- [ ] Guards for authentication/authorization
- [ ] Interceptors for logging/transformation
- [ ] Pipes for validation/transformation
- [ ] Unit and E2E tests

## References

- [NestJS Documentation](https://docs.nestjs.com/)
- [NestJS Fundamentals](https://docs.nestjs.com/fundamentals/custom-providers)
- [TypeORM with NestJS](https://docs.nestjs.com/techniques/database)
