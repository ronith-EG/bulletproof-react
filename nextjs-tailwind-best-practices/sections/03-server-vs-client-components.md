# 3. Server Components vs Client Components

## Decision Matrix

| Need                          | Use              |
| ----------------------------- | ---------------- |
| Fetch data from DB/API        | Server Component |
| Access backend resources      | Server Component |
| Keep sensitive info on server | Server Component |
| Static content rendering      | Server Component |
| Interactive UI (onClick)      | Client Component |
| useState, useEffect, useRef   | Client Component |
| Browser APIs (window, etc.)   | Client Component |
| Custom event listeners        | Client Component |

## Best Practices

- **Default to Server Components** — they are the default in the App Router. Only add `'use client'` when truly needed.
- **Push `'use client'` boundary as deep as possible** — wrap only the interactive leaf component, not entire page sections.
- **Compose Server + Client Components** — pass Server Components as `children` or props to Client Components.
- **Never import Server Components into Client Components** — instead pass them via the `children` prop pattern.
- **Use `server-only` package** to guarantee a module never leaks to the client bundle.

```tsx
// ✅ Good: Leaf-level client component
// components/ui/LikeButton.tsx
"use client";
export function LikeButton({ id }: { id: string }) {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>❤️</button>;
}

// app/post/[id]/page.tsx  (Server Component)
import { LikeButton } from "@/components/ui/LikeButton";
import { getPost } from "@/data/post";

export default async function PostPage({ params }: { params: { id: string } }) {
  const post = await getPost(params.id);
  return (
    <article>
      <h1>{post.title}</h1>
      <p>{post.content}</p>
      <LikeButton id={post.id} /> {/* Only this tiny piece is client JS */}
    </article>
  );
}
```
