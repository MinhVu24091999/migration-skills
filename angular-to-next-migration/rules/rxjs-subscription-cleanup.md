---
title: Subscription.unsubscribe to Cleanup
impact: HIGH
impactDescription: Memory leak prevention
tags: rxjs, subscription, cleanup, memory
---

## Subscription.unsubscribe to Cleanup

Angular manages subscriptions manually or with `takeUntil`. React's `useEffect` cleanup handles this automatically.

**Angular Subscription Management (before):**

```typescript
// Manual subscription management
@Component({ ... })
export class DataComponent implements OnInit, OnDestroy {
  private subscriptions: Subscription[] = [];
  // Or using Subscription.add()
  private subscription = new Subscription();

  data: Data[] = [];
  messages: Message[] = [];

  constructor(
    private dataService: DataService,
    private messageService: MessageService
  ) {}

  ngOnInit(): void {
    // Pattern 1: Array of subscriptions
    this.subscriptions.push(
      this.dataService.getData().subscribe(data => {
        this.data = data;
      })
    );

    this.subscriptions.push(
      this.messageService.getMessages().subscribe(messages => {
        this.messages = messages;
      })
    );

    // Pattern 2: Subscription.add()
    this.subscription.add(
      this.dataService.getUpdates().subscribe(update => {
        this.handleUpdate(update);
      })
    );

    this.subscription.add(
      interval(5000).subscribe(() => {
        this.refresh();
      })
    );
  }

  ngOnDestroy(): void {
    // Pattern 1: Unsubscribe all
    this.subscriptions.forEach(sub => sub.unsubscribe());

    // Pattern 2: Single unsubscribe
    this.subscription.unsubscribe();
  }
}

// WebSocket subscription
@Component({ ... })
export class ChatComponent implements OnInit, OnDestroy {
  private wsSubscription?: Subscription;

  ngOnInit(): void {
    this.wsSubscription = this.websocketService.connect()
      .subscribe(message => this.handleMessage(message));
  }

  ngOnDestroy(): void {
    this.wsSubscription?.unsubscribe();
    this.websocketService.disconnect();
  }
}
```

**Next.js useEffect Cleanup (after):**

**Pattern 1: Separate effects with cleanup**

```tsx
'use client'

import { useState, useEffect } from 'react'
import { getData, getMessages, subscribeToUpdates } from '@/lib/services'

export default function DataComponent() {
  const [data, setData] = useState<Data[]>([])
  const [messages, setMessages] = useState<Message[]>([])

  // Effect 1: Data fetching
  useEffect(() => {
    let cancelled = false

    getData().then(result => {
      if (!cancelled) setData(result)
    })

    return () => { cancelled = true }
  }, [])

  // Effect 2: Messages
  useEffect(() => {
    let cancelled = false

    getMessages().then(result => {
      if (!cancelled) setMessages(result)
    })

    return () => { cancelled = true }
  }, [])

  // Effect 3: Updates subscription
  useEffect(() => {
    const unsubscribe = subscribeToUpdates(update => {
      handleUpdate(update)
    })

    // Cleanup - equivalent to unsubscribe()
    return () => {
      unsubscribe()
    }
  }, [])

  // Effect 4: Polling
  useEffect(() => {
    const intervalId = setInterval(() => {
      refresh()
    }, 5000)

    return () => {
      clearInterval(intervalId)
    }
  }, [])

  return <div>...</div>
}
```

**Pattern 2: WebSocket with cleanup**

```tsx
'use client'

import { useState, useEffect, useRef } from 'react'

export default function ChatComponent() {
  const [messages, setMessages] = useState<Message[]>([])
  const wsRef = useRef<WebSocket | null>(null)

  useEffect(() => {
    // Connect
    const ws = new WebSocket('wss://api.example.com/chat')
    wsRef.current = ws

    ws.onmessage = (event) => {
      const message = JSON.parse(event.data)
      setMessages(prev => [...prev, message])
    }

    ws.onclose = () => {
      console.log('WebSocket closed')
    }

    // Cleanup - disconnect on unmount
    return () => {
      if (ws.readyState === WebSocket.OPEN) {
        ws.close()
      }
    }
  }, [])

  return <div>...</div>
}
```

**Pattern 3: AbortController for fetch**

```tsx
'use client'

import { useState, useEffect } from 'react'

export default function FetchComponent({ url }: { url: string }) {
  const [data, setData] = useState(null)

  useEffect(() => {
    const controller = new AbortController()

    fetch(url, { signal: controller.signal })
      .then(res => res.json())
      .then(setData)
      .catch(err => {
        if (err.name !== 'AbortError') {
          console.error(err)
        }
      })

    // Abort ongoing fetch on cleanup
    return () => {
      controller.abort()
    }
  }, [url])

  return <div>...</div>
}
```

**Pattern 4: Custom subscription hook**

```tsx
// hooks/useSubscription.ts
import { useEffect } from 'react'

type Unsubscribe = () => void
type Subscribe<T> = (callback: (value: T) => void) => Unsubscribe

export function useSubscription<T>(
  subscribe: Subscribe<T>,
  onValue: (value: T) => void
) {
  useEffect(() => {
    const unsubscribe = subscribe(onValue)
    return unsubscribe
  }, [subscribe, onValue])
}

// Usage
function MessageList() {
  const [messages, setMessages] = useState<Message[]>([])

  useSubscription(
    messageService.subscribe,
    (message) => setMessages(prev => [...prev, message])
  )

  return <div>...</div>
}
```

**Mapping:**

| Angular | React |
|---------|-------|
| `subscription.unsubscribe()` | Effect cleanup function |
| `subscriptions.push(sub)` | Multiple useEffect calls |
| `Subscription.add()` | Multiple cleanup actions |
| `ngOnDestroy` | Effect cleanup runs on unmount |
| Manual unsubscribe | Automatic with useEffect |
| Subscription array | Not needed |
