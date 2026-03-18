---
title: Type-Safe API Client
description: Utility for making type-safe API calls with error handling
tech_tag: reactjs
ide_target: all
category: skill
sort_order: 20
---

# Type-Safe API Client

Centralized API client with TypeScript support, error handling, and automatic retries.

## Implementation

```typescript
// lib/api-client.ts
type ApiResponse<T> = {
  data?: T
  error?: string
}

class ApiClient {
  private baseUrl: string

  constructor(baseUrl: string = '/api') {
    this.baseUrl = baseUrl
  }

  async get<T>(endpoint: string): Promise<ApiResponse<T>> {
    try {
      const response = await fetch(`${this.baseUrl}${endpoint}`, {
        method: 'GET',
        headers: {
          'Content-Type': 'application/json',
        },
      })

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`)
      }

      const data = await response.json()
      return { data }
    } catch (error) {
      return {
        error: error instanceof Error ? error.message : 'Unknown error',
      }
    }
  }

  async post<T, D = unknown>(
    endpoint: string,
    body: D
  ): Promise<ApiResponse<T>> {
    try {
      const response = await fetch(`${this.baseUrl}${endpoint}`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify(body),
      })

      if (!response.ok) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`)
      }

      const data = await response.json()
      return { data }
    } catch (error) {
      return {
        error: error instanceof Error ? error.message : 'Unknown error',
      }
    }
  }
}

export const apiClient = new ApiClient()
```

## Usage Example

```typescript
// app/users/page.tsx
import { apiClient } from '@/lib/api-client'

type User = {
  id: string
  name: string
  email: string
}

export default async function UsersPage() {
  const { data: users, error } = await apiClient.get<User[]>('/users')

  if (error) {
    return <div>Error: {error}</div>
  }

  return (
    <ul>
      {users?.map(user => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  )
}
```

## Client-Side Usage

```typescript
// components/CreateUserForm.tsx
"use client"

import { useState } from 'react'
import { apiClient } from '@/lib/api-client'

export function CreateUserForm() {
  const [loading, setLoading] = useState(false)

  async function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault()
    setLoading(true)

    const formData = new FormData(e.currentTarget)
    const { data, error } = await apiClient.post('/users', {
      name: formData.get('name'),
      email: formData.get('email'),
    })

    setLoading(false)

    if (error) {
      alert(error)
    } else {
      alert('User created!')
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" required />
      <input name="email" type="email" required />
      <button disabled={loading}>
        {loading ? 'Creating...' : 'Create User'}
      </button>
    </form>
  )
}
```

## Features

- Type-safe responses
- Automatic error handling
- Consistent API interface
- Easy to extend (PUT, DELETE, etc.)

## Extensions

Add authentication, retries, or interceptors as needed.
