# 5. Server Actions & Mutations

## Best Practices

- **Define actions in separate files** with `'use server'` at the top. Co-locate them in `features/*/actions/`.
- **Always validate inputs** with Zod or similar on the server — never trust client data.
- **Use `useActionState`** (React 19) for form state management with pending/error states.
- **Use `useFormStatus`** for loading indicators on submit buttons.
- **Call `revalidatePath()` or `revalidateTag()`** after mutations to refresh cached data.
- **Return structured responses** — not just success/failure, but typed error messages for form fields.
- **Use `redirect()`** after successful mutations when appropriate.

```tsx
// features/auth/actions/login.ts
"use server";
import { z } from "zod";
import { redirect } from "next/navigation";

const LoginSchema = z.object({
  email: z.string().email("Invalid email"),
  password: z.string().min(8, "Password must be at least 8 characters"),
});

export async function loginAction(prevState: any, formData: FormData) {
  const parsed = LoginSchema.safeParse({
    email: formData.get("email"),
    password: formData.get("password"),
  });

  if (!parsed.success) {
    return { errors: parsed.error.flatten().fieldErrors };
  }

  const { email, password } = parsed.data;
  // ... authenticate user
  redirect("/dashboard");
}
```
