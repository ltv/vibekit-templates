---
title: useDebounce Hook
description: Custom hook for debouncing values to reduce unnecessary re-renders
tech_tag: reactjs
ide_target: all
category: skill
sort_order: 10
---

# useDebounce Hook

Debounce hook to delay updating a value until after a specified delay. Useful for search inputs and API calls.

## Implementation

```typescript
// hooks/useDebounce.ts
import { useEffect, useState } from 'react'

export function useDebounce<T>(value: T, delay: number = 500): T {
  const [debouncedValue, setDebouncedValue] = useState<T>(value)

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value)
    }, delay)

    return () => {
      clearTimeout(timer)
    }
  }, [value, delay])

  return debouncedValue
}
```

## Usage Example

```typescript
// components/SearchInput.tsx
"use client"

import { useState, useEffect } from 'react'
import { useDebounce } from '@/hooks/useDebounce'

export function SearchInput() {
  const [searchTerm, setSearchTerm] = useState('')
  const debouncedSearch = useDebounce(searchTerm, 500)

  useEffect(() => {
    if (debouncedSearch) {
      // API call only happens after 500ms of no typing
      fetch(`/api/search?q=${debouncedSearch}`)
        .then(res => res.json())
        .then(data => console.log(data))
    }
  }, [debouncedSearch])

  return (
    <input
      type="text"
      value={searchTerm}
      onChange={(e) => setSearchTerm(e.target.value)}
      placeholder="Search..."
    />
  )
}
```

## Benefits

- **Performance**: Reduces API calls
- **UX**: Smooth typing experience
- **Cost**: Fewer server requests

## Use Cases

- Search inputs
- Form validation
- Window resize handlers
- Scroll event handlers

## TypeScript Support

Fully typed with generics for any value type.

## Reference

[React Hooks](https://react.dev/reference/react)
