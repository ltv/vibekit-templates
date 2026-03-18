# Sections

This file defines all sections, their ordering, impact levels, and descriptions.
The section ID (in parentheses) is the filename prefix used to group rules.

---

## 1. Dependency Injection (di)

**Impact:** CRITICAL  
**Description:** Proper dependency injection is fundamental to NestJS architecture. It enables testability, modularity, and loose coupling.

## 2. Module Organization (module)

**Impact:** HIGH  
**Description:** Well-organized modules improve maintainability and scalability. Feature-based organization is preferred over layer-based.

## 3. Controller Patterns (controller)

**Impact:** HIGH  
**Description:** Controllers handle HTTP requests and responses. Proper patterns ensure clean, testable APIs.

## 4. Service Layer (service)

**Impact:** HIGH  
**Description:** Services contain business logic. Proper service design ensures separation of concerns and reusability.

## 5. Validation & DTOs (dto)

**Impact:** MEDIUM  
**Description:** DTOs with validation ensure type safety and data integrity at API boundaries.

## 6. Exception Handling (exception)

**Impact:** MEDIUM  
**Description:** Proper exception handling provides clear error messages and maintains application stability.

## 7. Testing (testing)

**Impact:** MEDIUM  
**Description:** Comprehensive testing ensures code quality and prevents regressions.
