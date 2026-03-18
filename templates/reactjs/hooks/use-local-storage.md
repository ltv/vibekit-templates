---
title: useLocalStorage Hook
description: Sync React state with localStorage for persistent data
tech_tag: reactjs
ide_target: all
category: skill
sort_order: 10
---

# useLocalStorage Hook

Custom hook to persist state in localStorage with automatic sync across tabs.

## Implementation

```typescript
// hooks/useLocalStorage.ts
"use client"

import { useState, useEffect } from 'react'

export function useLocalStorage<T>(
  key: string,
  initialValue: T
): [T, (value: T | ((val: T) => T)) => void] {
  // Get from localStorage or use initial value
  const [storedValue, setStoredValue] = useState<T>(() => {
    if (typeof window === 'undefined') {
      return initialValue
    }

    try {
      const item = window.localStorage.getItem(key)
      return item ? JSON.parse(item) : initialValue
    } catch (error) {
      console.error(`Error loading localStorage key "${key}":`, error)
      return initialValue
    }
  })

  // Update localStorage when state changes
  const setValue = (value: T | ((val: T) => T)) => {
    try {
      const valueToStore =
        value instanceof Function ? value(storedValue) : value
      
      setStoredValue(valueToStore)
      
      if (typeof window !== 'undefined') {
        window.localStorage.setItem(key, JSON.stringify(valueToStore))
      }
    } catch (error) {
      console.error(`Error setting localStorage key "${key}":`, error)
    }
  }

  // Sync across tabs
  useEffect(() => {
    const handleStorageChange = (e: StorageEvent) => {
      if (e.key === key && e.newValue) {
        setStoredValue(JSON.parse(e.newValue))
      }
    }

    window.addEventListener('storage', handleStorageChange)
    return () => window.removeEventListener('storage', handleStorageChange)
  }, [key])

  return [storedValue, setValue]
}
```

## Usage Example

```typescript
// components/ThemeToggle.tsx
"use client"

import { useLocalStorage } from '@/hooks/useLocalStorage'

export function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage<'light' | 'dark'>('theme', 'light')

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Current theme: {theme}
    </button>
  )
}
```

## Features

- SSR-safe (checks for `window`)
- Type-safe with generics
- Syncs across browser tabs
- Error handling
- Supports functional updates

## Use Cases

- Theme preferences
- User settings
- Form drafts
- Shopping cart
- Recently viewed items

## Reference

[Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
