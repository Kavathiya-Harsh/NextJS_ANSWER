# Next.js — University Examination Answer Sheet
> **Complete study guide • 50 questions • 3-mark and 6-mark answers • diagrams, flowcharts, tables and code**
>
> **Reading tip:** Learn the bold definition first, understand the diagram, then revise the numbered points. Mermaid diagrams render in many Markdown viewers (GitHub, VS Code extensions, Obsidian). If they do not render, use the hand-drawable text version below each diagram.

---

## Contents
- [Part 1 — Foundations](#part-1--foundations)
- [Part 2 — Rendering and Data](#part-2--rendering--data)
- [Part 3 — Forms and Backend](#part-3--forms--backend)
- [Part 4 — Authentication and State](#part-4--authentication--state)
- [Part 5 — Advanced and Production](#part-5--advanced--production)
- [Final Revision Kit](#final-revision-kit)

---

# Part 1 — Foundations

## 01. Introduction to Next.js

### Q1. What is Next.js? Explain any four key features with examples. **[3 marks]**

**Answer:** Next.js is a **React framework** used to build full-stack web applications. It adds routing, rendering, data-fetching and performance features on top of React.

Four key features:
1. **File-based routing:** `app/about/page.tsx` automatically creates the `/about` route.
2. **Server Components:** Components can render on the server and fetch data without sending that component's JavaScript to the browser.
3. **Rendering flexibility:** Supports server rendering, static generation and client-side interactivity.
4. **Built-in optimization:** `next/image` optimizes images and `next/font` helps load fonts efficiently.

**Example:**
```tsx
// app/about/page.tsx
export default function AboutPage() {
  return <h1>About Us</h1>;
}
```
Visiting `/about` displays the page.

**Quick memory chart:**

| Feature | Purpose |
|---|---|
| App Router | Organizes pages by folders and files |
| Server Components | Render UI and fetch data on the server |
| `next/image` | Image optimization |
| Metadata API | Page title and SEO metadata |

---

### Q2. Difference between a library and a framework. Why is React a library and Next.js a framework? **[3 marks]**

**Answer:** A **library** provides functions or tools that the developer calls when needed. A **framework** provides an application structure and controls important parts of the application lifecycle.

| Basis | Library (React) | Framework (Next.js) |
|---|---|---|
| Control | Developer decides how to organize the app | Framework provides conventions and structure |
| Routing | Add a routing solution separately if required | Built-in file-based routing |
| Rendering | Primarily UI library; rendering setup is chosen by developer | Provides server, static and client rendering options |
| Example | `useState()` to manage component state | `app/page.tsx` defines a route |

**Simple relationship:**
```text
Next.js application
       |
       +---- React components (UI)
       +---- App Router
       +---- Rendering and data features
       +---- Optimization and deployment support
```
React is called a library because it focuses on building user interfaces. Next.js is called a framework because it supplies conventions and a wider application architecture using React.

---

### Q3. Problems of a traditional React SPA and how Next.js solves them. **[3 marks]**

**Answer:** In a traditional client-rendered **Single-Page Application (SPA)**, the browser often downloads JavaScript first and then renders much of the page.

| Traditional SPA challenge | How Next.js helps |
|---|---|
| Initial content may appear slowly while JavaScript loads | Server rendering or static prerendering can send HTML early |
| Search engines/social crawlers may have difficulty with client-only content | Pre-rendered HTML and Metadata API improve discoverability |
| Developer must configure routing and optimization separately | Built-in App Router, image and font optimization |
| Large client bundles can affect loading | Server Components and code splitting can reduce client JavaScript |

**Rendering flow:**
![Q3 — Rendering flow](./nextjs-diagrams/q3-rendering-flow.png)

```mermaid
flowchart LR
 A[Browser requests page] --> B[Next.js server]
 B --> C[HTML rendered or prerendered]
 C --> D[Browser displays content]
 D --> E[JavaScript hydrates interactive parts]
```

**Hand-drawable text version:**
```text
[Browser requests page] --> [Next.js server] --> [HTML rendered/prerendered]
                                                            |
                                                            v
[JS hydrates interactive parts] <-- [Browser displays content]
```
**Conclusion:** Next.js does not eliminate every performance or SEO problem automatically, but it provides tools to address them.

---

## 02. Project Setup and Structure

### Q4. What is the `public/` folder? How are files accessed? **[3 marks]**

**Answer:** The `public/` folder stores static assets such as images, icons, PDFs and other files that should be served directly.

- Files are referenced from the website root.
- Do not include `public` in the URL.
- The filename and path are case-sensitive on many production systems.

**Example structure:**
```text
my-app/
├── app/
│   └── page.tsx
└── public/
    ├── logo.png
    └── images/
        └── banner.jpg
```
```tsx
export default function Home() {
  return (
    <main>
      <img src="/logo.png" alt="Company logo" />
      <img src="/images/banner.jpg" alt="Banner" />
    </main>
  );
}
```
The browser URLs are `/logo.png` and `/images/banner.jpg`. For optimized images, prefer `next/image` where suitable.

---

### Q5. Explain the folder and file structure of a Next.js App Router project. **[6 marks]**

**Answer:** The **App Router** uses the `app/` directory. Folders define route segments, while special files such as `page.tsx` and `layout.tsx` define route UI and shared layouts.

**Typical structure:**
```text
my-next-app/
├── app/
│   ├── layout.tsx       # Required root layout
│   ├── page.tsx         # Home route: /
│   ├── globals.css      # Global styles
│   ├── about/
│   │   └── page.tsx     # /about
│   ├── products/
│   │   ├── page.tsx     # /products
│   │   └── [id]/
│   │       └── page.tsx # /products/123
│   ├── dashboard/
│   │   ├── layout.tsx   # Dashboard layout
│   │   └── page.tsx     # /dashboard
│   └── api/
│       └── products/
│           └── route.ts # API endpoint
├── public/              # Public static assets
├── components/          # Reusable UI components (convention)
├── lib/                 # Utilities and data access (convention)
├── next.config.ts       # Next.js configuration
├── package.json         # Dependencies and scripts
├── tsconfig.json        # TypeScript configuration
└── .env.local           # Local environment variables
```

**Important files:**

| File/folder | Purpose |
|---|---|
| `app/` | Routes, layouts and route-level UI |
| `page.tsx` | Makes a route segment publicly accessible |
| `layout.tsx` | Shared UI that remains across child navigation |
| `loading.tsx` | Loading fallback for a route segment |
| `error.tsx` | Error boundary UI; must be a Client Component |
| `not-found.tsx` | Not-found UI |
| `route.ts` | HTTP Route Handler |
| `public/` | Static assets served from the site root |
| `next.config.ts` | Framework configuration |
| `package.json` | Dependencies and scripts |
| `.env.local` | Local environment values; secrets must not be exposed to the browser |

**Route mapping diagram:**
![Q5 — Route mapping diagram](./nextjs-diagrams/q5-route-mapping-diagram.png)

```mermaid
flowchart TD
 A["app/"] --> B["page.tsx"]
 A --> C["about/"]
 C --> D["page.tsx"]
 A --> E["products/"]
 E --> F["page.tsx"]
 E --> G["[id]/"]
 G --> H["page.tsx"]
```

**Hand-drawable text version:**
```text
                  [app/]
          /         |          \
         v          v           v
   [page.tsx]   [about/]    [products/]
                   |          /       \
                   v         v         v
              [page.tsx] [page.tsx]  [[id]/]
                                        |
                                        v
                                    [page.tsx]
```
Routes produced: `/`, `/about`, `/products`, and `/products/:id`.

**Exam note:** `components/` and `lib/` are common organizational conventions, not mandatory special Next.js directories.

---

### Q6. Compare Pages Router and App Router. **[6 marks]**

**Answer:** Next.js supports two routing systems. The **Pages Router** uses the `pages/` directory. The newer **App Router** uses the `app/` directory and supports React Server Components and nested layouts.

**Folder structures:**
```text
Pages Router                 App Router
pages/                       app/
├── index.tsx                ├── layout.tsx
├── about.tsx                ├── page.tsx
├── products/                ├── about/
│   └── [id].tsx             │   └── page.tsx
└── api/                     └── products/
    └── hello.ts                 └── [id]/
                                     └── page.tsx
```

| Basis | Pages Router | App Router |
|---|---|---|
| Main folder | `pages/` | `app/` |
| Page file | `index.tsx`, route file | `page.tsx` |
| Shared layout | Commonly `_app.tsx` or custom layouts | `layout.tsx` at route segments |
| Data fetching | `getServerSideProps`, `getStaticProps`, etc. | Async Server Components and supported data APIs |
| API endpoint | `pages/api/...` | `app/.../route.ts` |
| Error/loading conventions | Custom `_error` and page-level patterns | `error.tsx`, `loading.tsx`, `not-found.tsx` |
| React Server Components | Not the App Router model | Supported by default in App Router |

**Special Pages Router files:** `_app.tsx` wraps pages, `_document.tsx` customizes the document structure, and `pages/api/` contains API routes.

**Special App Router files:** `layout.tsx`, `page.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, `route.ts`, `template.tsx` and `default.tsx` have defined conventions.

**When to use:** Use App Router for new applications unless a project requirement says otherwise. Continue using Pages Router in an existing application when migration is not required; both are supported.

---

## 03. Routing and Navigation

### Q7. Difference between `[...slug]` and `[[...slug]]`. **[3 marks]**

**Answer:** Both are catch-all dynamic route segments, but the optional version also matches the route when no segment is provided.

| Route folder | Matches | Does not match |
|---|---|---|
| `[...slug]` | `/docs/a`, `/docs/a/b` | `/docs` |
| `[[...slug]]` | `/docs`, `/docs/a`, `/docs/a/b` | — |

**Examples:**
```text
app/docs/[...slug]/page.tsx
app/shop/[[...slug]]/page.tsx
```
For `[...slug]`, `slug` is an array of strings and must contain at least one segment. For `[[...slug]]`, it may be `undefined`.

```tsx
// app/docs/[...slug]/page.tsx
export default async function Page({
  params,
}: {
  params: Promise<{ slug: string[] }>;
}) {
  const { slug } = await params;
  return <p>{slug.join(" / ")}</p>;
}
```

---

### Q8. What are route groups `(group)`? **[3 marks]**

**Answer:** **Route groups** are folders whose names are wrapped in parentheses. They organize routes or allow different layouts without adding the group name to the URL.

**Example:**
```text
app/
├── (marketing)/
│   ├── layout.tsx
│   ├── about/
│   │   └── page.tsx
│   └── contact/
│       └── page.tsx
└── (account)/
    ├── layout.tsx
    └── login/
        └── page.tsx
```
URLs are `/about`, `/contact` and `/login`; `(marketing)` and `(account)` do not appear in the URL.

**Benefits:** Organizes large projects, separates layout areas, and groups related routes. Ensure route groups do not create duplicate URL paths.

---

### Q9. Difference between `<Link>` and HTML `<a>`. **[3 marks]**

**Answer:** Next.js `<Link>` is a navigation component built on the anchor element and designed for client-side navigation within a Next.js application.

| `<Link>` | `<a>` |
|---|---|
| Used for internal Next.js navigation | Standard HTML link |
| Enables client-side route transitions | Normally performs a browser navigation/document request |
| Supports Next.js prefetching behavior | Does not provide Next.js route prefetching |
| Import from `next/link` | Built into HTML |

```tsx
import Link from "next/link";

export default function Menu() {
  return (
    <nav>
      <Link href="/about">About</Link>
      <a href="https://example.com">External website</a>
    </nav>
  );
}
```
**Rule:** Prefer `<Link>` for internal routes. Use a normal anchor for external destinations or ordinary file downloads when appropriate.

---

### Q10. Explain file-based routing in App Router, including route types and navigation. **[6 marks]**

**Answer:** In **file-based routing**, Next.js creates URL paths from folders inside `app/`. A `page.tsx` file makes that route accessible.

**1. Static and nested routes**
```text
app/
├── page.tsx                 -> /
└── blog/
    ├── page.tsx             -> /blog
    └── latest/
        └── page.tsx         -> /blog/latest
```

**2. Dynamic route `[id]`:**
```text
app/products/[id]/page.tsx   -> /products/10
```
```tsx
export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  return <h1>Product ID: {id}</h1>;
}
```
In current App Router conventions, `params` is asynchronous and should be awaited.

**3. Catch-all routes**
- `[...slug]`: matches one or more segments, e.g. `/docs/a/b`.
- `[[...slug]]`: also matches the base route, e.g. `/docs`.

**4. Navigation with `<Link>`**
```tsx
import Link from "next/link";

<Link href="/products/10">View product</Link>
```

**5. Programmatic navigation with `useRouter()`**
```tsx
"use client";

import { useRouter } from "next/navigation";

export default function OpenProducts() {
  const router = useRouter();
  return <button onClick={() => router.push("/products")}>
    Open products
  </button>;
}
```
`useRouter()` is a Client Component hook. Common methods include `push()`, `replace()`, `back()`, `forward()` and `refresh()`.

**Route map:**
![Q10 — Route map](./nextjs-diagrams/q10-route-map.png)

```mermaid
flowchart TD
 A["app/"] --> B["page.tsx: /"]
 A --> C["products/"]
 C --> D["page.tsx: /products"]
 C --> E["[id]/page.tsx: /products/:id"]
 A --> F["docs/[...slug]/page.tsx"]
```

**Hand-drawable text version:**
```text
                       [app/]
            /            |             \
           v             v              v
  [page.tsx: /]     [products/]    [docs/[...slug]/page.tsx]
                     /       \
                    v         v
    [page.tsx: /products]   [[id]/page.tsx: /products/:id]
```

---

## 04. Layouts

### Q11. What is layout persistence? **[3 marks]**

**Answer:** **Layout persistence** means a shared App Router layout is preserved during navigation between its child routes instead of being fully recreated on every page change.

For example, when a user moves from `/dashboard/profile` to `/dashboard/settings`, the dashboard sidebar and header can remain visible while the page content changes.

```text
Dashboard Layout (persistent)
+----------------------------------+
| Header                           |
+----------+-----------------------+
| Sidebar  | Profile page          |
|          |      ↓ navigation     |
|          | Settings page         |
+----------+-----------------------+
```
The shared layout state may remain, while the child page segment changes. A layout does not automatically preserve state if the user navigates outside its shared route segment.

---

### Q12. How is a nested layout created? Dashboard sidebar example. **[3 marks]**

**Answer:** Create a `layout.tsx` inside the dashboard route folder. It receives `children` and places them beside shared UI such as a sidebar.

**Structure:**
```text
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── profile/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```
```tsx
// app/dashboard/layout.tsx
export default function DashboardLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <div style={{ display: "flex", gap: 24 }}>
      <aside>
        <p>Dashboard</p>
        <p>Profile</p>
        <p>Settings</p>
      </aside>
      <main>{children}</main>
    </div>
  );
}
```
The sidebar appears on `/dashboard`, `/dashboard/profile` and `/dashboard/settings`.

---

### Q13. Explain layouts, root layout and nested layouts. **[6 marks]**

**Answer:** A **layout** is shared UI around pages in a route segment. It receives a `children` prop representing the active page or nested segment.

**1. Root layout**
- Located at `app/layout.tsx`.
- Required in the App Router.
- Defines `<html>` and `<body>`.
- Common place for global fonts, metadata and shared providers.

```tsx
// app/layout.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "My Application",
  description: "A Next.js application",
};

export default function RootLayout({
  children,
}: Readonly<{ children: React.ReactNode }>) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

**2. Nested layout**
A layout inside a folder wraps only that folder's route subtree.

```text
app/
├── layout.tsx              # Root layout
├── page.tsx
└── dashboard/
    ├── layout.tsx          # Dashboard layout
    ├── page.tsx
    ├── profile/page.tsx
    └── settings/page.tsx
```

**Layout nesting diagram:**
![Q13 — Layout nesting diagram](./nextjs-diagrams/q13-layout-nesting-diagram.png)

```mermaid
flowchart TD
 A[Root Layout] --> B[Home Page]
 A --> C[Dashboard Layout]
 C --> D[Dashboard Home]
 C --> E[Profile Page]
 C --> F[Settings Page]
```

**Hand-drawable text version:**
```text
                [Root Layout]
                 /         \
                v           v
          [Home Page]  [Dashboard Layout]
                        /       |       \
                       v        v        v
            [Dashboard Home] [Profile] [Settings]
```
For `/dashboard/profile`, the root layout wraps the dashboard layout, which wraps the profile page.

**Advantages:** Reuse, consistent navigation, reduced duplication, and persistent shared UI.

**Diagram to draw:** Nested layout tree. **Labels:** Root Layout, Dashboard Layout, Page. **Place:** After explaining root and nested layouts.

---

# Part 2 — Rendering and Data

## 05. Server and Client Components

### Q14. Explain Server Components and Client Components. **[3 marks]**

**Answer:** In the App Router, components are **Server Components by default**. A Client Component is marked with `"use client"` and is used when browser interactivity is required.

| Server Component | Client Component |
|---|---|
| Runs on the server | Participates in browser-side interactivity |
| Can access server-side data sources securely | Can use state, effects and browser APIs |
| Cannot use client hooks such as `useState` | Can use hooks and event handlers |
| Good for static UI and data fetching | Good for interactive controls |

```tsx
// Server Component: app/users/page.tsx
export default async function UsersPage() {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");
  const users = await res.json();
  return <p>Users loaded: {users.length}</p>;
}
```
```tsx
// Client Component
"use client";
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```
Use Client Components only where interactivity, state, effects or browser-only APIs are needed.

---

### Q15. What is `"use client"`? Why are hooks and event handlers used in Client Components? **[3 marks]**

**Answer:** `"use client"` is a **client boundary directive** placed at the top of a module. It tells Next.js that the module and its imported client-side dependency graph belong to the client bundle.

React hooks such as `useState` and browser event handlers such as `onClick` need client-side interactivity.

```tsx
"use client";

import { useState } from "react";

export default function LikeButton() {
  const [liked, setLiked] = useState(false);

  return (
    <button onClick={() => setLiked(!liked)}>
      {liked ? "Liked" : "Like"}
    </button>
  );
}
```
Without the directive, the component is treated as a Server Component by default and cannot use client-only hooks or event handlers.

**Important:** Do not add `"use client"` to every file. Keep the client boundary as low in the component tree as practical.

---

### Q16. How can a Server Component pass data to a Client Component? What props can be passed? **[3 marks]**

**Answer:** A Server Component can fetch data and pass it to a Client Component through **props**.

```tsx
// app/users/page.tsx — Server Component
import UserList from "./UserList";

export default async function Page() {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");
  const users = await res.json();

  return <UserList users={users} />;
}
```
```tsx
// app/users/UserList.tsx — Client Component
"use client";

type User = { id: number; name: string };

export default function UserList({ users }: { users: User[] }) {
  return <ul>{users.map(user => <li key={user.id}>{user.name}</li>)}</ul>;
}
```
**Allowed data:** Props crossing the Server-to-Client boundary must be serializable by React, such as strings, numbers, booleans, arrays, plain objects and supported serializable values. Do not pass ordinary functions, database connections or class instances as normal props.

---

## 06. Data Fetching and UI States

### Q17. Explain `loading.tsx`, `error.tsx` and `not-found.tsx`. **[3 marks]**

**Answer:** These special files provide route-level UI for loading, errors and missing resources.

| File | Purpose | When shown |
|---|---|---|
| `loading.tsx` | Loading fallback, usually shown while route content is loading | During supported route-segment loading |
| `error.tsx` | Error boundary UI | When an error in its segment subtree is thrown |
| `not-found.tsx` | Not-found UI | When `notFound()` is called or a not-found route is selected |

**Examples:**
```tsx
// app/products/loading.tsx
export default function Loading() {
  return <p>Loading products...</p>;
}
```
```tsx
// app/products/error.tsx
"use client";

export default function Error({
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <p>Something went wrong.</p>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}
```
```tsx
// app/products/[id]/page.tsx
import { notFound } from "next/navigation";

export default async function Product({ params }: {
  params: Promise<{ id: string }>
}) {
  const { id } = await params;
  const product = await getProduct(id); // application function
  if (!product) notFound();
  return <h1>{product.name}</h1>;
}
```
`error.tsx` must be a Client Component. A root-level `error.tsx` does not catch errors in the root layout; `global-error.tsx` is used for that special case.

---

### Q18. Difference between server-side and client-side data fetching. **[3 marks]**

**Answer:** **Server-side fetching** obtains data on the server before or during rendering. **Client-side fetching** obtains data in the browser after the component loads or in response to user actions.

| Server-side | Client-side |
|---|---|
| Runs on server | Runs in browser |
| Can access private server resources without exposing secrets | Must not expose private API keys |
| Good for initial page data | Good for live search, polling and user-triggered refresh |
| Can render data into initial response | Often shows a loading state before data arrives |

**Server example:**
```tsx
export default async function Page() {
  const res = await fetch("https://api.example.com/products");
  const products = await res.json();
  return <pre>{JSON.stringify(products, null, 2)}</pre>;
}
```
**Client example:**
```tsx
"use client";
import { useEffect, useState } from "react";

export default function ClockData() {
  const [message, setMessage] = useState("Loading...");
  useEffect(() => {
    fetch("/api/status")
      .then(res => res.json())
      .then(data => setMessage(data.message))
      .catch(() => setMessage("Could not load"));
  }, []);
  return <p>{message}</p>;
}
```
**Preferred for initial data:** Server-side fetching is often preferred in App Router because it can render useful content before browser-side effects run.

---

### Q19. What is `<Suspense>`? Show loading UI for one slow section. **[3 marks]**

**Answer:** React **`<Suspense>`** lets an application display a fallback UI while a child component is waiting for a supported asynchronous operation.

```tsx
import { Suspense } from "react";
import Reviews from "./Reviews";

export default function ProductPage() {
  return (
    <main>
      <h1>Product details</h1>
      <Suspense fallback={<p>Loading reviews...</p>}>
        <Reviews />
      </Suspense>
    </main>
  );
}
```
```tsx
// Reviews.tsx — Server Component
export default async function Reviews() {
  const reviews = await getReviews(); // slow data operation
  return <p>Total reviews: {reviews.length}</p>;
}
```

**Flow:**
![Q19 — Flow](./nextjs-diagrams/q19-flow.png)

```mermaid
flowchart TD
 A[Render page] --> B[Product details]
 A --> C[Reviews data pending]
 C --> D[Show fallback]
 C --> E[Data arrives]
 E --> F[Show reviews]
```

**Hand-drawable text version:**
```text
             [Render page]
             /           \
            v             v
  [Product details]   [Reviews data pending]
                        /               \
                       v                 v
                [Show fallback]    [Data arrives]
                                         |
                                         v
                                   [Show reviews]
```
Suspense allows the fast parts of the page to appear without waiting for the slow section. It is not a replacement for handling errors.

---

### Q20. Explain data fetching in Server Components, parallel fetching, loading and error handling. **[6 marks]**

**Answer:** App Router Server Components can be declared `async` and can use `await` to fetch data on the server. This avoids requiring a client-side effect for basic initial data.

**1. Fetch with async/await**
```tsx
export default async function ProductsPage() {
  const response = await fetch("https://api.example.com/products");
  if (!response.ok) throw new Error("Unable to load products");
  const products = await response.json();

  return <ul>{products.map((p: { id: number; name: string }) =>
    <li key={p.id}>{p.name}</li>
  )}</ul>;
}
```

**2. Fetch independent data in parallel**
Use `Promise.all()` when requests do not depend on one another. This avoids a sequential waterfall.
```tsx
export default async function Dashboard() {
  const [usersRes, ordersRes] = await Promise.all([
    fetch("https://api.example.com/users"),
    fetch("https://api.example.com/orders"),
  ]);

  if (!usersRes.ok || !ordersRes.ok) {
    throw new Error("Dashboard data could not be loaded");
  }

  const [users, orders] = await Promise.all([
    usersRes.json(),
    ordersRes.json(),
  ]);

  return <p>Users: {users.length}, Orders: {orders.length}</p>;
}
```

**Sequential vs parallel:**
![Q20 — Sequential vs parallel](./nextjs-diagrams/q20-sequential-vs-parallel.png)

```mermaid
flowchart TD
 subgraph Sequential
 A1[Request A] --> B1[Wait] --> C1[Request B] --> D1[Render]
 end
 subgraph Parallel
 A2[Request A] --> C2[Both complete]
 B2[Request B] --> C2
 C2 --> D2[Render]
 end
```

**Hand-drawable text version:**
```text
Sequential:
[Request A] --> [Wait] --> [Request B] --> [Render]

Parallel:
[Request A] --\
               +--> [Both complete] --> [Render]
[Request B] --/
```

**3. Loading UI**
- `loading.tsx` supplies a route-segment fallback.
- `<Suspense fallback={...}>` supplies a local fallback for a slower section.

**4. Error handling**
- Throw an error for an unexpected failure; a nearby `error.tsx` can display recovery UI.
- Check `response.ok` because `fetch()` does not reject just because an HTTP response is 404 or 500.
- For an expected missing record, use `notFound()`.

**5. Missing data example**
```tsx
import { notFound } from "next/navigation";

export default async function ProductPage({
  params,
}: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const product = await findProduct(id);

  if (!product) notFound();

  return <h1>{product.name}</h1>;
}
```

**Conclusion:** Use async Server Components for initial server data, parallelize independent requests, and provide loading, error and not-found UI at the appropriate level.

---

## 07. Rendering

### Q21. Difference between static and dynamic rendering. **[3 marks]**

**Answer:** **Static rendering** produces a route ahead of a user's request, such as during build or revalidation. **Dynamic rendering** renders a route in response to a request when request-time data or APIs make it dynamic.

| Static rendering | Dynamic rendering |
|---|---|
| Output can be reused and cached | Output depends on request-time information |
| Good for mostly unchanged content | Good for personalized or frequently changing content |
| Examples: public about page, documentation page | Examples: user-specific dashboard, request-personalized account page |

**Concept:**
```text
Static:  Build/revalidate -> HTML ready -> many visitors receive cached output
Dynamic: Visitor request -> server renders using request-specific data -> response
```
Actual behavior depends on the route's data access and caching configuration.

---

### Q22. What is Incremental Static Regeneration (ISR)? Blog updates every hour. **[3 marks]**

**Answer:** **Incremental Static Regeneration (ISR)** allows statically generated content to be refreshed after a specified revalidation interval without requiring a full application rebuild.

```tsx
// app/blog/page.tsx
export const revalidate = 3600; // 1 hour

export default async function BlogPage() {
  const res = await fetch("https://api.example.com/posts");
  const posts = await res.json();
  return <h1>Blog posts: {posts.length}</h1>;
}
```
**Working:**
![Q22 — Working](./nextjs-diagrams/q22-working.png)

```mermaid
flowchart TD
 A[Page generated] --> B[Cached page served]
 B --> C[Revalidation interval passes]
 C --> D[Next request can trigger refresh]
 D --> E[Fresh content generated and cache updated]
```

**Hand-drawable text version:**
```text
[Page generated]
       |
       v
[Cached page served]
       |
       v
[Revalidation interval passes]
       |
       v
[Next request triggers refresh]
       |
       v
[Fresh content generated & cache updated]
```
ISR is useful for blogs, product catalogs and news pages where content changes periodically but does not need a unique render for every visitor. Revalidation is not necessarily an exact scheduled refresh at the interval boundary; it is a freshness threshold that can trigger regeneration on a later request.

---

### Q23. What is `generateStaticParams`? **[3 marks]**

**Answer:** `generateStaticParams()` is an App Router function used to specify dynamic route parameters that should be generated at build time.

```tsx
// app/products/[id]/page.tsx
export async function generateStaticParams() {
  return [
    { id: "1" },
    { id: "2" },
    { id: "3" },
  ];
}

export default async function ProductPage({
  params,
}: {
  params: Promise<{ id: string }>;
}) {
  const { id } = await params;
  return <h1>Product {id}</h1>;
}
```
It pre-generates routes such as `/products/1`, `/products/2` and `/products/3`.

**Flow:** Fetch/build parameter list → generate route HTML → serve pre-rendered page. It is useful for known product, blog or documentation pages.

---

### Q24. Explain CSR, SSR, SSG and ISR with examples and comparison. **[6 marks]**

**Answer:** Next.js supports several rendering strategies. The appropriate choice depends on freshness, personalization and performance requirements.

**1. Client-Side Rendering (CSR)**
- Browser downloads JavaScript and fetches data after the page loads.
- Example: a live search result panel.
- Use when data depends on browser interaction or changes frequently after user input.

**2. Server-Side Rendering (SSR)**
- Server renders a response for a request using request-specific data.
- Example: a personalized account page.
- Use when the response must reflect request-time information.

**3. Static Site Generation (SSG)**
- HTML is generated ahead of time, commonly during build.
- Example: an about page or known documentation pages.
- `generateStaticParams()` can predefine dynamic route paths.

**4. Incremental Static Regeneration (ISR)**
- Static output is cached and refreshed after a revalidation period or on demand.
- Example: a blog index refreshed with `revalidate = 3600`.

**Comparison table:**

| Method | Where/when data is fetched | Freshness | Example |
|---|---|---|---|
| CSR | Browser after page loads | Depends on client requests | Live search |
| SSR | Server for a request | Request-time | Personalized account |
| SSG | Build/prerender time | Until rebuilt/revalidated | About page |
| ISR | Static generation plus revalidation | Periodically/on demand | Blog catalogue |

**Decision chart:**
![Q24 — Decision chart](./nextjs-diagrams/q24-decision-chart.png)

```mermaid
flowchart TD
 A[Choose rendering strategy] --> B{Needs browser interaction?}
 B -->|Yes| C[CSR for interactive data]
 B -->|No| D{Needs request-specific data?}
 D -->|Yes| E[Dynamic server rendering]
 D -->|No| F{Can content be reused?}
 F -->|Yes, changes rarely| G[Static generation]
 F -->|Yes, changes periodically| H[ISR]
```

**Hand-drawable text version:**
```text
[Choose rendering strategy]
            |
            v
<Needs browser interaction?> -- Yes --> [CSR]
            |
            No
            v
<Needs request-specific data?> -- Yes --> [SSR (Dynamic)]
            |
            No
            v
<Can content be reused?>
   |-- Rarely changes -------> [SSG (Static)]
   |-- Changes periodically -> [ISR]
```
**Conclusion:** Prefer static or cached server rendering for reusable content; use dynamic rendering or CSR when request-specific or interactive data requires it.

---

## 08. Caching and Revalidation

### Q25. Difference between `revalidatePath()` and `revalidateTag()`. **[3 marks]**

**Answer:** Both APIs support on-demand cache invalidation, but they target different scopes.

| `revalidatePath()` | `revalidateTag()` |
|---|---|
| Revalidates cached data associated with a specific route path | Revalidates data associated with a cache tag |
| Useful when a particular page or route must be refreshed | Useful when shared data is used by multiple routes |
| Example: refresh `/products` after adding a product | Example: refresh all data tagged `products` |

```tsx
import { revalidatePath, revalidateTag } from "next/cache";

revalidatePath("/products");
revalidateTag("products", "max");
```
The second argument to `revalidateTag` specifies the cache-life profile in current APIs. In a Server Action, revalidation can update the UI after a mutation. Exact cache effects depend on the API context and current Next.js version.

---

### Q26. Explain `force-cache`, `no-store` and `next: { revalidate }`. **[3 marks]**

**Answer:** These options control the caching behavior of a server-side `fetch()` request.

**1. `force-cache` — reuse cached data**
```tsx
const res = await fetch("https://api.example.com/products", {
  cache: "force-cache",
});
```

**2. `no-store` — do not use the persistent Data Cache**
```tsx
const res = await fetch("https://api.example.com/profile", {
  cache: "no-store",
});
```

**3. Time-based revalidation**
```tsx
const res = await fetch("https://api.example.com/news", {
  next: { revalidate: 60 },
});
```
The data may be reused and revalidated after 60 seconds.

| Option | Meaning | Suitable use |
|---|---|---|
| `force-cache` | Prefer cached response | Stable catalogue data |
| `no-store` | Fetch fresh data without persistent caching | Frequently changing/private data |
| `revalidate: 60` | Cache with a 60-second revalidation interval | News or product data |

**Note:** Defaults and caching behavior have changed across Next.js releases. State the option explicitly in exam examples.

---

### Q27. Explain caching and revalidation, time-based and on-demand methods. **[6 marks]**

**Answer:** **Caching** stores the result of an operation so it can be reused, reducing repeated work and improving response time. Next.js provides caching and revalidation mechanisms for data and rendered routes.

**1. Why caching is used**
- Reduces repeated database/API requests.
- Improves page response time.
- Reduces server workload.
- Makes reusable content efficient to deliver.

**2. Time-based revalidation**
A route or fetch can be configured to become eligible for revalidation after a time interval.
```tsx
// Route-level example
export const revalidate = 3600;
```
```tsx
// Fetch-level example
const res = await fetch("https://api.example.com/posts", {
  next: { revalidate: 3600 },
});
```

**3. On-demand revalidation**
Use it after a known data change, such as an administrator editing a product.
```tsx
"use server";
import { revalidatePath, revalidateTag } from "next/cache";

export async function updateProduct() {
  // Update product in database here.
  revalidatePath("/products");
  // Or invalidate data associated with a tag:
  revalidateTag("products", "max");
}
```
- `revalidatePath("/products")`: targets a route path.
- `revalidateTag("products", "max")`: targets tagged cached data.

**4. Time-based vs on-demand**

| Time-based | On-demand |
|---|---|
| Triggered by elapsed time and a later request | Triggered by application code |
| Good for periodic updates | Good after create/update/delete |
| Example: refresh a blog periodically | Example: refresh catalogue after admin saves |

**Lifecycle:**
![Q27 — Lifecycle](./nextjs-diagrams/q27-lifecycle.png)

```mermaid
flowchart TD
 A[Request data] --> B[Cache result]
 B --> C{Revalidation needed?}
 C -->|No| D[Reuse cached data]
 C -->|Time interval| E[Time-based revalidation]
 C -->|Mutation event| F[On-demand revalidation]
 E --> G[Fresh data becomes available]
 F --> G
```

**Hand-drawable text version:**
```text
[Request data] --> [Cache result] --> <Revalidation needed?>
                                         |-- No -------------> [Reuse cached data]
                                         |-- Time interval --> [Time-based] --\
                                         |-- Mutation event -> [On-demand]  --+--> [Fresh data]
```
**Conclusion:** Cache data that can safely be reused. Select time-based revalidation for periodic freshness and on-demand revalidation when the application knows data has changed.

---

### Q28. Explain four caching layers: Request Memoization, Data Cache, Full Route Cache and Client Router Cache. **[6 marks]**

**Answer:** Next.js uses several caching mechanisms at different stages. They have different scopes and lifetimes.

| Layer | What it stores | Scope/purpose |
|---|---|---|
| Request Memoization | Results of identical supported `GET` fetch calls during one render/request | Avoid duplicate work in a render |
| Data Cache | Cached server data from eligible fetch operations | Reuse data across requests |
| Full Route Cache | Prerendered route output (HTML/RSC payload where applicable) | Reuse rendered route output |
| Client Router Cache | Previously visited or prefetched route segments in browser memory | Make client navigation faster |

**Simplified relationship:**
![Q28 — Simplified relationship](./nextjs-diagrams/q28-simplified-relationship.png)

```mermaid
flowchart TD
 A[Incoming request] --> B[Request Memoization]
 B --> C[Data Cache]
 C --> D[Render Server Components]
 D --> E[Full Route Cache where eligible]
 E --> F[HTML / RSC response]
 F --> G[Client Router Cache]
 G --> H[Fast client navigation]
```

**Hand-drawable text version:**
```text
[Incoming request]
       |
       v
[1. Request Memoization] (per-request dedup)
       |
       v
[2. Data Cache] (persistent fetch cache)
       |
       v
[Render Server Components]
       |
       v
[3. Full Route Cache] (HTML / RSC payload)
       |
       v
[4. Client Router Cache] (browser memory) --> [Fast navigation]
```

**Examples:**
1. **Request Memoization:** Two components call the same supported fetch during one render; the result can be reused.
2. **Data Cache:** A product API response is cached and reused according to its cache policy.
3. **Full Route Cache:** A static product information route is prerendered and reused.
4. **Client Router Cache:** When navigating between routes with `<Link>`, route segments may be prefetched and reused in the browser.

**Important distinctions:**
- Request memoization is limited to a render/request lifecycle; it is not a persistent cache.
- Data Cache stores eligible data results beyond one render.
- Full Route Cache stores rendered route output for eligible routes.
- Client Router Cache is browser-side and concerns navigation.
- Dynamic routes and uncached/request-specific data affect which server caches can be used.

**Exam diagram:** Draw four boxes from server request processing to browser navigation and label each cache with its scope.

---

# Part 3 — Forms and Backend

## 09. Forms and Validation

### Q29. Why is server-side validation needed when client-side validation exists? **[3 marks]**

**Answer:** **Server-side validation** checks submitted data on the server before it is trusted or stored. Client-side validation improves user experience, but it can be bypassed.

Reasons:
1. A user can disable JavaScript or modify browser requests.
2. Attackers can send requests directly to an API or Server Action.
3. Server validation protects database integrity and enforces business rules.
4. It provides a trusted validation boundary.

**Validation flow:**
![Q29 — Validation flow](./nextjs-diagrams/q29-validation-flow.png)

```mermaid
flowchart TD
 A[User enters data] --> B[Client-side validation]
 B -->|Invalid| C[Show field errors]
 B -->|Valid| D[Send to server]
 D --> E[Server-side validation]
 E -->|Invalid| F[Reject request]
 E -->|Valid| G[Perform database operation]
```

**Hand-drawable text version:**
```text
[User enters data] --> [Client-side validation]
                          |-- Invalid --> [Show field errors]
                          |-- Valid ----> [Send to server]
                                                |
                                                v
                                      [Server-side validation]
                                         |-- Invalid --> [Reject request]
                                         |-- Valid ----> [Save to database]
```
**Conclusion:** Client validation is for convenience; server validation is mandatory for security and data correctness.

---

### Q30. What is React Hook Form? Explain `register`, `handleSubmit` and `formState.errors`. **[3 marks]**

**Answer:** **React Hook Form** is a React library that simplifies form state management and validation with minimal re-rendering.

- `register`: connects an input to the form and defines rules.
- `handleSubmit`: validates and then calls the submit callback.
- `formState.errors`: contains validation errors for fields.

```tsx
"use client";
import { useForm } from "react-hook-form";

type LoginData = { email: string; password: string };

export default function LoginForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm<LoginData>();

  const onSubmit = (data: LoginData) => {
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input
        {...register("email", { required: "Email is required" })}
        placeholder="Email"
      />
      {errors.email && <p>{errors.email.message}</p>}

      <input
        type="password"
        {...register("password", {
          required: "Password is required",
          minLength: { value: 6, message: "Minimum 6 characters" },
        })}
        placeholder="Password"
      />
      {errors.password && <p>{errors.password.message}</p>}

      <button type="submit">Login</button>
    </form>
  );
}
```
This example demonstrates client-side validation. The server must validate credentials again.

---

### Q31. What is Zod? Create a registration schema and integrate it with React Hook Form. **[6 marks]**

**Answer:** **Zod** is a TypeScript-first schema validation library. It defines expected data shapes and checks whether submitted values satisfy the rules.

**1. Create a schema**
```tsx
import { z } from "zod";

export const registerSchema = z.object({
  name: z.string().min(2, "Name must contain at least 2 characters"),
  email: z.string().email("Enter a valid email"),
  password: z.string().min(6, "Password must contain at least 6 characters"),
});

export type RegisterData = z.infer<typeof registerSchema>;
```

**2. Validate data directly**
```tsx
const result = registerSchema.safeParse({
  name: "Harsh",
  email: "harsh@example.com",
  password: "secret123",
});

if (result.success) {
  console.log("Valid:", result.data);
} else {
  console.log(result.error.flatten().fieldErrors);
}
```

**3. Integrate with React Hook Form**
Install the packages `react-hook-form`, `zod` and `@hookform/resolvers`.
```tsx
"use client";

import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  name: z.string().min(2, "Enter at least 2 characters"),
  email: z.string().email("Invalid email"),
  password: z.string().min(6, "Minimum 6 characters"),
});

type FormData = z.infer<typeof schema>;

export default function RegisterForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<FormData>({
    resolver: zodResolver(schema),
  });

  async function onSubmit(data: FormData) {
    console.log(data);
    // Send data to a server endpoint/action.
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input placeholder="Name" {...register("name")} />
      <p>{errors.name?.message}</p>

      <input placeholder="Email" {...register("email")} />
      <p>{errors.email?.message}</p>

      <input type="password" placeholder="Password" {...register("password")} />
      <p>{errors.password?.message}</p>

      <button disabled={isSubmitting}>
        {isSubmitting ? "Submitting..." : "Register"}
      </button>
    </form>
  );
}
```

**Validation flow:**
![Q31 — Validation flow](./nextjs-diagrams/q31-validation-flow.png)

```mermaid
flowchart TD
 A[User fills form] --> B[React Hook Form receives values]
 B --> C[Zod resolver checks schema]
 C --> D{Valid?}
 D -->|No| E[Display field errors]
 D -->|Yes| F[Call submit function]
 F --> G[Server validates again]
 G --> H[Save data]
```

**Hand-drawable text version:**
```text
[User fills form] --> [React Hook Form] --> [Zod resolver]
                                                 |
                                                 v
                                             <Valid?>
                                            /        \
                                          No          Yes
                                          v            v
                            [Display errors]   [Submit function]
                                                      |
                                                      v
                                            [Server validates again] --> [Save data]
```

**Advantages:** Reusable schemas, clear validation rules, TypeScript type inference and consistent error messages.

**Security note:** Never rely only on browser validation. Validate again on the server and hash passwords before storing them.

---

## 10. Server Actions

### Q32. Difference between expected and unexpected errors in Server Actions. **[3 marks]**

**Answer:** An **expected error** is a known outcome of an operation, such as invalid input or an email already registered. An **unexpected error** is an unanticipated failure, such as a database outage or programming bug.

| Expected error | Unexpected error |
|---|---|
| Known and anticipated | Unplanned exception |
| Return a structured error state/message | Throw the error |
| Example: invalid form fields | Example: database connection failure |

```tsx
// Expected outcome pattern
return { message: "Email is already registered" };

// Unexpected failure pattern
throw new Error("Database operation failed");
```
Use `useActionState` to display expected validation/business errors. Use `error.tsx` boundaries for unexpected rendering errors. Do not expose sensitive internal error details to users.

---

### Q33. How can a Server Action be called outside a form, such as from a button? **[3 marks]**

**Answer:** A Server Action can be imported into a Client Component and invoked from an event handler. The action must be defined in a module marked with `"use server"`.

```tsx
// app/actions.ts
"use server";

export async function saveItem() {
  // Perform a secure server-side operation.
  console.log("Item saved");
}
```
```tsx
// app/SaveButton.tsx
"use client";

import { saveItem } from "./actions";
import { useTransition } from "react";

export default function SaveButton() {
  const [pending, startTransition] = useTransition();

  return (
    <button
      disabled={pending}
      onClick={() => startTransition(() => saveItem())}
    >
      {pending ? "Saving..." : "Save"}
    </button>
  );
}
```
`useTransition` provides a pending state for the action. The server action must still authenticate, authorize and validate the request.

---

### Q34. Explain Server Actions, `"use server"`, forms, validation, `useActionState`, revalidation and redirect. **[6 marks]**

**Answer:** **Server Actions** are asynchronous server functions that can be invoked from supported React/Next.js UI interactions. They are commonly used for form submissions and data mutations.

**1. `"use server"` directive**
- Put it inside an async function to mark that function as a Server Action.
- Or put it at the top of a module to mark exported async functions in that file as Server Actions.

```tsx
// app/actions.ts
"use server";

export async function createUser(formData: FormData) {
  // Runs on the server.
}
```

**2. Use with a form**
```tsx
<form action={createUser}>
  <input name="name" required />
  <input name="email" type="email" required />
  <button type="submit">Create</button>
</form>
```

**3. Validate inside the action**
```tsx
"use server";

import { z } from "zod";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

const schema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
});

export async function createUser(formData: FormData) {
  const parsed = schema.safeParse({
    name: formData.get("name"),
    email: formData.get("email"),
  });

  if (!parsed.success) {
    return { message: "Please enter valid details." };
  }

  // Authenticate/authorize as appropriate, then save parsed.data.
  await saveUser(parsed.data);

  revalidatePath("/users");
  redirect("/users");
}
```
`saveUser()` represents an application-specific database function. The action must validate all untrusted input and check authorization.

**4. Show errors and pending state with `useActionState`**
```tsx
"use client";

import { useActionState } from "react";
import { createUser } from "./actions";

const initialState = { message: "" };

export default function UserForm() {
  const [state, formAction, pending] =
    useActionState(createUser, initialState);

  return (
    <form action={formAction}>
      <input name="name" placeholder="Name" />
      <input name="email" type="email" placeholder="Email" />
      <button disabled={pending}>
        {pending ? "Saving..." : "Create"}
      </button>
      <p>{state?.message}</p>
    </form>
  );
}
```
For this exact example, the action's TypeScript return type should be made consistent with the `initialState` shape and the action state expected by `useActionState`.

**5. Revalidate and redirect**
- `revalidatePath("/users")` refreshes cache associated with the path.
- `revalidateTag(...)` revalidates tagged data.
- `redirect("/users")` sends the user to the destination after success.

**Workflow:**
![Q34 — Workflow](./nextjs-diagrams/q34-workflow.png)

```mermaid
flowchart TD
 A[Submit form] --> B[Server Action]
 B --> C[Read FormData]
 C --> D[Validate with Zod]
 D -->|Invalid| E[Return error state]
 E --> F[Display errors]
 D -->|Valid| G[Authorize and save]
 G --> H[Revalidate cache]
 H --> I[Redirect to list]
```

**Hand-drawable text version:**
```text
[Submit form] --> [Server Action] --> [Read FormData] --> [Validate with Zod]
                                                               |
                                          +--------------------+--------------------+
                                          | Invalid                                 | Valid
                                          v                                         v
                                [Return error state]                      [Authorize & save]
                                          |                                         |
                                          v                                         v
                                  [Display errors]                        [Revalidate cache]
                                                                                    |
                                                                                    v
                                                                           [Redirect to list]
```

---

## 11. Backend and API Route Handlers

### Q35. How does a Route Handler read route parameters, query parameters and request body? **[3 marks]**

**Answer:** A **Route Handler** is defined in a `route.ts` file and uses standard Web `Request`/`Response` APIs (or Next.js response helpers).

**1. Route parameters**
```tsx
// app/api/products/[id]/route.ts
export async function GET(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  return Response.json({ productId: id });
}
```

**2. Query parameters**
```tsx
export async function GET(request: Request) {
  const { searchParams } = new URL(request.url);
  const search = searchParams.get("search");
  return Response.json({ search });
}
```
In a real file, only one `GET` export is allowed per route; combine the examples into one handler if both are needed.

**3. Request body**
```tsx
export async function POST(request: Request) {
  const body = await request.json();
  return Response.json({ received: body }, { status: 201 });
}
```
Always validate the body before using it.

---

### Q36. Explain HTTP status codes 200, 201, 400, 401, 404 and 500. **[3 marks]**

**Answer:** HTTP status codes indicate the result of a request.

| Code | Meaning | When to return |
|---|---|---|
| `200 OK` | Request succeeded | Successful read or update with response |
| `201 Created` | Resource created | Successful POST that creates a resource |
| `400 Bad Request` | Invalid request | Missing or invalid input |
| `401 Unauthorized` | Authentication required/failed | Missing or invalid credentials |
| `404 Not Found` | Resource not found | Requested record or route does not exist |
| `500 Internal Server Error` | Unexpected server failure | Unhandled server-side failure |

**Example:**
```tsx
return Response.json({ error: "Invalid input" }, { status: 400 });
```
A `401` concerns authentication; a `403 Forbidden` is commonly used when an authenticated user lacks permission.

---

### Q37. What is a Route Handler? Difference from Server Action; design products CRUD API. **[6 marks]**

**Answer:** A **Route Handler** is a function exported from `route.ts` that handles HTTP requests such as GET, POST, PATCH and DELETE. It is useful for building APIs consumed by browsers, mobile apps or other services.

**1. File structure**
```text
app/
└── api/
    └── products/
        ├── route.ts          # Collection endpoint
        └── [id]/
            └── route.ts      # Single-product endpoint
```
URLs:
- `/api/products` — collection
- `/api/products/10` — one product

**2. CRUD operations**
| Method | Operation | Example | Typical success status |
|---|---|---|---|
| GET | Read all products | `GET /api/products` | 200 |
| GET | Read one product | `GET /api/products/10` | 200; 404 if missing |
| POST | Create product | `POST /api/products` | 201 |
| PATCH | Partially update product | `PATCH /api/products/10` | 200 or 204 |
| DELETE | Delete product | `DELETE /api/products/10` | 200 or 204 |

**3. Example collection handler**
```tsx
// app/api/products/route.ts
export async function GET() {
  const products = await getAllProducts();
  return Response.json(products, { status: 200 });
}

export async function POST(request: Request) {
  const body = await request.json();

  if (!body.name || typeof body.price !== "number") {
    return Response.json({ error: "Invalid product" }, { status: 400 });
  }

  const product = await createProduct(body);
  return Response.json(product, { status: 201 });
}
```

**4. Example dynamic handler**
```tsx
// app/api/products/[id]/route.ts
export async function GET(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const product = await getProductById(id);

  if (!product) {
    return Response.json({ error: "Product not found" }, { status: 404 });
  }
  return Response.json(product, { status: 200 });
}

export async function PATCH(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const body = await request.json();
  const product = await updateProduct(id, body);

  if (!product) {
    return Response.json({ error: "Product not found" }, { status: 404 });
  }
  return Response.json(product, { status: 200 });
}

export async function DELETE(
  request: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  const { id } = await params;
  const deleted = await deleteProduct(id);

  if (!deleted) {
    return Response.json({ error: "Product not found" }, { status: 404 });
  }
  return new Response(null, { status: 204 });
}
```
`getAllProducts`, `createProduct`, `getProductById`, `updateProduct` and `deleteProduct` are placeholders for real database functions.

**CRUD flow:**
![Q37 — CRUD flow](./nextjs-diagrams/q37-crud-flow.png)

```mermaid
flowchart TD
 A[Client] --> B["/api/products"]
 B --> C[GET: Read]
 B --> D[POST: Create]
 E["Client /api/products/id"] --> F[PATCH: Update]
 E --> G[DELETE: Remove]
 C --> H[Database]
 D --> H
 F --> H
 G --> H
```

**Hand-drawable text version:**
```text
[Client] --------------------> [/api/products]
                                  |-- GET  (Read)   --\
                                  |-- POST (Create) --+--> [Database]
                                                      |
[Client /api/products/id] ---> [Route Handler]        |
                                  |-- PATCH  (Update) +
                                  |-- DELETE (Remove)-/
```

**Security:** Authenticate and authorize requests, validate all input, avoid exposing secrets, and return appropriate status codes.

---

### Q38. Compare Server Actions and Route Handlers in detail. **[6 marks]**

**Answer:** Both execute server-side logic, but they serve different purposes.

| Basis | Server Actions | Route Handlers |
|---|---|---|
| Definition | Async server function marked with `"use server"` | HTTP method exports in `route.ts` |
| Invocation | React form action or supported client interaction | HTTP request to a URL |
| Main purpose | Mutations initiated by the application's React UI | Build API endpoints |
| HTTP methods | Framework-managed action request; not manually designed as REST methods | Explicit methods such as GET, POST, PUT, PATCH, DELETE |
| Consumers | Primarily the application's React UI | Browser, mobile app, third-party service or other client |
| Form support | Direct integration with `<form action>` | Client sends an HTTP request |
| Revalidation | Can call `revalidatePath` and `revalidateTag` | Can also invoke cache APIs where appropriate |
| Example | Submit a profile form | `/api/profile` endpoint |

**When to use:**
- Use **Server Actions** for UI-driven mutations such as creating a record from a form.
- Use **Route Handlers** when an explicit HTTP API is needed, especially for external consumers, webhooks or REST-style endpoints.

**Architecture comparison:**
![Q38 — Architecture comparison](./nextjs-diagrams/q38-architecture-comparison.png)

```mermaid
flowchart LR
 A[React Form] --> B[Server Action]
 B --> C[Validate and mutate DB]
 D[Mobile / External Client] --> E[Route Handler URL]
 E --> F[Validate and process]
 F --> C
```

**Hand-drawable text version:**
```text
[React Form] ----------------> [Server Action] -----> [Validate & mutate DB]
                                                             ^
[Mobile / External Client] --> [Route Handler URL] ----------+
```
**Important:** Neither mechanism removes the need for authentication, authorization, validation and safe error handling.

---

# Part 4 — Authentication and State

## 13. Authentication and Authorization

### Q39. Difference between authentication and authorization. Why check authorization on the server? **[3 marks]**

**Answer:**
- **Authentication** verifies who the user is. Example: logging in with an email and password.
- **Authorization** determines what an authenticated user is allowed to do. Example: only an administrator can delete users.

| Authentication | Authorization |
|---|---|
| Identity verification | Permission checking |
| Answers “Who are you?” | Answers “What may you do?” |
| Usually occurs at login/session establishment | Checked when accessing protected resources |

**Flow:**
![Q39 — Flow](./nextjs-diagrams/q39-flow.png)

```mermaid
flowchart TD
 A[User request] --> B[Authenticate identity]
 B -->|Failed| C["401 response / login"]
 B -->|Success| D[Check permission]
 D -->|Not allowed| E[403 Forbidden]
 D -->|Allowed| F[Access resource]
```

**Hand-drawable text version:**
```text
[User request] --> [Authenticate identity]
                      |-- Failed ---> [401 Unauthorized / Login]
                      |-- Success --> [Check permission]
                                         |-- Not allowed --> [403 Forbidden]
                                         |-- Allowed ------> [Access resource]
```
Authorization must be checked on the server because browser-side checks can be modified or bypassed. A hidden button is not a security boundary.

---

### Q40. What are cookies and why store sessions in them? Explain secure options. **[3 marks]**

**Answer:** A **cookie** is a small piece of data stored by the browser and sent with matching requests. A session cookie can hold an opaque session identifier that lets the server look up the user's session.

**Options:**
- `httpOnly`: JavaScript cannot read the cookie; helps reduce token theft through XSS.
- `secure`: Cookie is sent only over HTTPS.
- `sameSite`: Controls cross-site sending; helps reduce CSRF risk.
- `maxAge`: Sets cookie lifetime in seconds.

```tsx
import { cookies } from "next/headers";

export async function setSessionCookie(sessionId: string) {
  const cookieStore = await cookies();

  cookieStore.set("session", sessionId, {
    httpOnly: true,
    secure: process.env.NODE_ENV === "production",
    sameSite: "lax",
    path: "/",
    maxAge: 60 * 60 * 24,
  });
}
```
**Session flow:**
```text
Browser                    Server
   | ---- login details ----> |
   | <--- session cookie ---- |
   | --- cookie on request -> |
   | <-- protected response - |
```
Use HTTPS, a strong unpredictable session ID, server-side expiry and appropriate CSRF protection.

---

### Q41. Explain session-based and token-based (JWT) authentication. **[3 marks]**

**Answer:** Web applications commonly use session-based or token-based authentication.

**Session-based authentication**
1. User logs in.
2. Server creates a session and stores it (often in a database/cache).
3. Browser receives a session ID cookie.
4. Server checks the session ID on later requests.

**JWT-based authentication**
1. User logs in.
2. Server issues a signed JSON Web Token (JWT).
3. Client sends the token with later requests, commonly in an Authorization header.
4. Server verifies the signature and claims.

| Session-based | JWT-based |
|---|---|
| Session state stored on server | Claims are carried in signed token |
| Easy central session revocation | Revocation requires additional design, e.g. short expiry/denylist |
| Often uses secure cookies | Often sent as bearer token; secure storage is important |
| Good for traditional web sessions | Useful in distributed/API scenarios |

**JWT flow:**
![Q41 — JWT flow](./nextjs-diagrams/q41-jwt-flow.png)

```mermaid
sequenceDiagram
 participant U as User
 participant S as Server
 U->>S: Login credentials
 S-->>U: Signed JWT
 U->>S: Request + token
 S->>S: Verify signature and claims
 S-->>U: Protected response
```

**Hand-drawable text version:**
```text
User                                Server
  | --- 1. Login credentials --------> |
  | <-- 2. Signed JWT ---------------- |
  | --- 3. Request + token ----------> |
  |                                    | (Verify signature & claims)
  | <-- 4. Protected response -------- |
```
A JWT is signed, not automatically encrypted. Do not put passwords or secrets in its payload.

---

## 14. State Management

### Q42. Difference between local and global state. Why use Zustand? **[3 marks]**

**Answer:** **Local state** belongs to one component or a small component subtree. **Global state** is shared across unrelated components or many areas of an application.

| Local state | Global state |
|---|---|
| Used by one component or nearby children | Shared across multiple parts of app |
| Example: open/closed dropdown | Example: theme, cart or logged-in UI state |
| Often managed by `useState` | Can be managed by Context or a store library |

**Why Zustand?**
- Simple API and small setup.
- Components can subscribe to selected store values.
- Avoids manually passing props through many component levels.
- Useful for shared client-side state.

**Data flow:**
```text
Header --------\
                \
Cart Page -------> Global Store (cart items)
                /
Product Page ---/
```
Do not put every value in global state; keep state local when only one component needs it.

---

### Q43. What is Zustand? Create and use a counter or theme store. **[3 marks]**

**Answer:** **Zustand** is a lightweight state-management library for React. A store contains shared state and actions to update it.

Install:
```bash
npm install zustand
```

**Create a store:**
```tsx
// store/useCounterStore.ts
import { create } from "zustand";

type CounterStore = {
  count: number;
  increase: () => void;
  decrease: () => void;
};

export const useCounterStore = create<CounterStore>((set) => ({
  count: 0,
  increase: () => set((state) => ({ count: state.count + 1 })),
  decrease: () => set((state) => ({ count: state.count - 1 })),
}));
```

**Use it in a component:**
```tsx
"use client";

import { useCounterStore } from "@/store/useCounterStore";

export default function Counter() {
  const count = useCounterStore(state => state.count);
  const increase = useCounterStore(state => state.increase);
  const decrease = useCounterStore(state => state.decrease);

  return (
    <div>
      <h2>{count}</h2>
      <button onClick={decrease}>-</button>
      <button onClick={increase}>+</button>
    </div>
  );
}
```

**Working diagram:**
![Q43 — Working diagram](./nextjs-diagrams/q43-working-diagram.png)

```mermaid
flowchart LR
 A[Component] --> B[Zustand Store]
 B --> C[State: count]
 A --> D[Action: increase]
 D --> B
 B --> A
```

**Hand-drawable text version:**
```text
[Component] -- reads state --> [Zustand Store (count)]
     |                                  ^  |
     +---- calls action (increase) -----+  |
     ^                                     |
     +--------- re-renders on update ------+
```
The store is shared by components that use the same hook. Zustand is for client state; server data should still be fetched and secured appropriately.

---

# Part 5 — Advanced and Production

## 16. Images, Fonts and Performance

### Q44. Explain `next/image` and `next/font` with performance benefits. **[3 marks]**

**Answer:** Next.js provides built-in image and font optimization features.

**1. `next/image`**
The `Image` component helps optimize image delivery, including responsive sizing and modern image formats where supported.
```tsx
import Image from "next/image";

export default function Logo() {
  return (
    <Image
      src="/logo.png"
      alt="Company logo"
      width={160}
      height={80}
    />
  );
}
```
Benefits: appropriate image sizing, responsive delivery, lazy loading by default for many images, and reduced layout shift when dimensions are specified.

**2. `next/font`**
Loads and self-hosts fonts as part of the build so the browser does not need to request the font from a third-party provider.
```tsx
import { Inter } from "next/font/google";

const inter = Inter({ subsets: ["latin"] });

export default function RootLayout({
  children,
}: { children: React.ReactNode }) {
  return (
    <html lang="en">
      <body className={inter.className}>{children}</body>
    </html>
  );
}
```
Benefits: reduced external network dependency, optimized font loading and improved control over layout.

---

### Q45. What is code splitting? Explain `next/dynamic`. **[3 marks]**

**Answer:** **Code splitting** divides application JavaScript into smaller chunks so the browser does not need to download all code at the beginning.

`next/dynamic` loads a component dynamically. It is useful for heavy components that are not needed immediately.

```tsx
"use client";

import dynamic from "next/dynamic";

const Chart = dynamic(() => import("./Chart"), {
  loading: () => <p>Loading chart...</p>,
});

export default function Dashboard() {
  return (
    <main>
      <h1>Dashboard</h1>
      <Chart />
    </main>
  );
}
```

**Flow:**
![Q45 — Flow](./nextjs-diagrams/q45-flow.png)

```mermaid
flowchart TD
 A[Application] --> B[Initial bundle]
 A --> C[Separate chart chunk]
 B --> D[Page appears]
 D --> E[Chart needed]
 E --> C
 C --> F[Chart displayed]
```

**Hand-drawable text version:**
```text
                [Application]
                /           \
               v             v
      [Initial bundle]   [Separate chart chunk]
             |                     ^
             v                     | (loaded when needed)
       [Page appears] ---> [Chart needed] ---> [Chart displayed]
```
Benefits include smaller initial JavaScript, faster initial loading and loading expensive features only when required. Dynamic import is not automatically beneficial for every small component.

---

## 17. SEO and Metadata

### Q46. Explain Metadata API: static `metadata` and dynamic `generateMetadata()`. **[3 marks]**

**Answer:** The **Metadata API** defines page information such as title, description and social-sharing metadata. In the App Router, metadata can be static or generated dynamically.

**1. Static metadata**
```tsx
// app/about/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "About Us",
  description: "Learn more about our company.",
};

export default function AboutPage() {
  return <h1>About Us</h1>;
}
```

**2. Dynamic metadata**
```tsx
// app/products/[id]/page.tsx
import type { Metadata } from "next";

export async function generateMetadata({
  params,
}: {
  params: Promise<{ id: string }>;
}): Promise<Metadata> {
  const { id } = await params;
  const product = await getProduct(id);

  return {
    title: product ? product.name : "Product not found",
    description: product?.description ?? "Product details",
  };
}

export default async function ProductPage() {
  return <h1>Product details</h1>;
}
```
Use static metadata for fixed pages and `generateMetadata()` when metadata depends on route parameters or fetched data.

---

### Q47. What are `sitemap.ts` and `robots.ts`? **[3 marks]**

**Answer:** These are special metadata route files that help search engines understand a website's URL structure and crawling preferences.

**1. `sitemap.ts`**
Generates a sitemap listing important URLs.
```tsx
// app/sitemap.ts
import type { MetadataRoute } from "next";

export default function sitemap(): MetadataRoute.Sitemap {
  return [
    {
      url: "https://example.com",
      lastModified: new Date(),
    },
    {
      url: "https://example.com/about",
      lastModified: new Date(),
    },
  ];
}
```
Available at `/sitemap.xml`.

**2. `robots.ts`**
Defines crawler access rules and can point to the sitemap.
```tsx
// app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
  return {
    rules: {
      userAgent: "*",
      allow: "/",
      disallow: "/admin/",
    },
    sitemap: "https://example.com/sitemap.xml",
  };
}
```
Available at `/robots.txt`.

**Difference:**

| Sitemap | Robots |
|---|---|
| Lists URLs that can be discovered | Gives crawler instructions |
| Helps search engines discover pages | Can request that crawlers avoid selected paths |
| `/sitemap.xml` | `/robots.txt` |

**Important:** `robots.txt` is not access control. Protect private routes with authentication and authorization.

---

### Q48. What are Open Graph tags? Why are they important? **[3 marks]**

**Answer:** **Open Graph (OG) tags** are metadata properties that describe a page when it is shared on social platforms or messaging applications.

Common properties:
- `title`: title shown in the preview.
- `description`: short summary.
- `images`: preview image.
- `url`: canonical page URL.

```tsx
// app/blog/page.tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
  title: "Learning Next.js",
  description: "A beginner-friendly Next.js guide.",
  openGraph: {
    title: "Learning Next.js",
    description: "A beginner-friendly Next.js guide.",
    url: "https://example.com/blog",
    siteName: "Example",
    images: ["/og-image.png"],
    type: "website",
  },
};
```
**Importance:** OG tags create attractive and informative link previews, communicate page context and can improve engagement when links are shared. They do not directly guarantee higher search rankings.

**Preview concept:**
```text
+-----------------------------------+
| [Preview image]                   |
| Learning Next.js                  |
| A beginner-friendly Next.js guide |
| example.com                       |
+-----------------------------------+
```

---

## 18. Proxy and Request Interception

### Q49. What is `proxy.ts` in Next.js 16? Difference between redirect and rewrite; explain matcher. **[3 marks]**

**Answer:** In Next.js 16, **Proxy** is the convention used for code that runs before a request is completed. It can inspect a request and redirect, rewrite, modify headers or respond directly. The convention is `proxy.ts` (previously commonly known as Middleware).

**Redirect:** Sends a redirect response to the browser, changing the visible URL.

**Rewrite:** Internally serves another destination while keeping the original URL visible.

| Redirect | Rewrite |
|---|---|
| Browser is told to visit another URL | Request is internally routed to another destination |
| Address bar changes | Address bar remains the original URL |
| Example: `/old` → `/new` | `/store` internally serves `/shop` |

```tsx
// proxy.ts
import { NextResponse } from "next/server";
import type { NextRequest } from "next/server";

export function proxy(request: NextRequest) {
  if (request.nextUrl.pathname === "/old") {
    return NextResponse.redirect(new URL("/new", request.url));
  }

  if (request.nextUrl.pathname === "/store") {
    return NextResponse.rewrite(new URL("/shop", request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/old", "/store"],
};
```
**`matcher`:** Selects which paths should run through Proxy. It avoids running Proxy on routes that do not need it.

**Diagram:**
![Q49 — Diagram](./nextjs-diagrams/q49-diagram.png)

```mermaid
flowchart TD
 A[Incoming request] --> B[Matcher]
 B -->|No match| C[Continue normally]
 B -->|Match| D[proxy.ts]
 D --> E[Next]
 D --> F[Redirect]
 D --> G[Rewrite]
 D --> H[Direct response]
```

**Hand-drawable text version:**
```text
[Incoming request] --> [Matcher]
                          |-- No match --> [Continue normally]
                          |-- Match -----> [proxy.ts]
                                              |-- Next()
                                              |-- Redirect()
                                              |-- Rewrite()
                                              |-- Direct response
```

---

### Q50. How can `proxy.ts` redirect users who are not logged in to login? Why keep Proxy lightweight? **[3 marks]**

**Answer:** Proxy can perform an early check for a session cookie and redirect users who appear unauthenticated to the login page.

```tsx
// proxy.ts
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
  const session = request.cookies.get("session")?.value;

  if (!session) {
    const loginUrl = new URL("/login", request.url);
    loginUrl.searchParams.set("next", request.nextUrl.pathname);
    return NextResponse.redirect(loginUrl);
  }

  return NextResponse.next();
}

export const config = {
  matcher: ["/dashboard/:path*"],
};
```

**Working:**
![Q50 — Working](./nextjs-diagrams/q50-working.png)

```mermaid
flowchart TD
 A["Request /dashboard"] --> B[Proxy checks session cookie]
 B --> C{Cookie present?}
 C -->|No| D["Redirect to /login"]
 C -->|Yes| E[Continue to dashboard]
```

**Hand-drawable text version:**
```text
[Request /dashboard] --> [Proxy checks session cookie] --> <Cookie present?>
                                                              |-- No  --> [Redirect to /login]
                                                              |-- Yes --> [Continue to dashboard]
```

**Why Proxy should be lightweight:**
1. It runs on matching requests and should not perform expensive work.
2. Avoid slow database calls and large computations.
3. Use it for quick routing decisions and early checks.
4. Perform full session verification and authorization close to the protected data or in the server-side route/action.

**Critical security note:** Presence of a cookie alone does not prove that a session is valid. Verify the session securely on the server before returning protected data or performing a protected operation. Proxy is an optimization/early gate, not the only authorization layer.

---

# Final Revision Kit

## A. Important Definitions

| Term | Quick definition |
|---|---|
| Next.js | React framework for building full-stack web applications |
| App Router | File-system router based on the `app/` directory |
| Route segment | A folder level that contributes to a URL path |
| Layout | Shared UI wrapping child pages or segments |
| Server Component | Component rendered on the server by default in App Router |
| Client Component | Component marked with `"use client"` for client-side interactivity |
| Hydration | Connecting client JavaScript to server-rendered HTML to enable interactivity |
| CSR | Rendering/fetching primarily in the browser |
| SSR | Rendering a response on the server for a request |
| SSG | Generating page output ahead of user requests |
| ISR | Revalidating statically generated output over time or on demand |
| Cache | Stored result reused to reduce repeated work |
| Server Action | Async server function invoked through supported React interactions |
| Route Handler | HTTP method handler defined in `route.ts` |
| Authentication | Verification of a user's identity |
| Authorization | Verification of a user's permissions |
| Cookie | Browser-stored data sent with matching requests |
| JWT | Signed token carrying claims |
| Zustand | Lightweight state-management library for React |
| Zod | Schema validation library with TypeScript inference |
| Open Graph | Metadata protocol used to describe shared link previews |
| Proxy | Next.js request interception convention in Next.js 16 |

## B. Important Comparisons

### 1. Three router concepts
| Concept | Meaning |
|---|---|
| Dynamic `[id]` | One URL segment |
| Catch-all `[...slug]` | One or more URL segments |
| Optional catch-all `[[...slug]]` | Zero or more URL segments |

### 2. UI and data responsibilities
| Need | Recommended tool |
|---|---|
| Static server-rendered content | Server Component |
| Click handlers and local interactive state | Client Component |
| Internal navigation | `<Link>` |
| Programmatic navigation | `useRouter()` in Client Component |
| Route loading fallback | `loading.tsx` |
| Local slow-section fallback | `<Suspense>` |
| Unexpected route error UI | `error.tsx` |
| Missing record UI | `notFound()` + `not-found.tsx` |

### 3. Forms and backend
| Need | Tool |
|---|---|
| Manage form values | React Hook Form |
| Validate object shape | Zod |
| UI-driven server mutation | Server Action |
| Public/explicit HTTP API | Route Handler |
| Refresh a route after mutation | `revalidatePath()` |
| Refresh tagged data | `revalidateTag()` |

## C. Diagram and Flowchart Index

| Question | Topic | Recommended diagram | Essential labels | Priority |
|---|---|---|---|---|
| Q3 | SPA and Next.js | Rendering flow | Browser, server, HTML, hydration | High |
| Q5 | App Router structure | Folder tree | `app`, `page`, `layout`, `route` | High |
| Q6 | Routers | Side-by-side folder trees | `pages`, `app`, special files | High |
| Q8 | Route groups | Folder tree | `(marketing)`, `(account)`, URL paths | Medium |
| Q10 | File routing | Route tree | Static, dynamic, catch-all | High |
| Q12–Q13 | Layouts | Nested layout tree | Root, nested layout, children | High |
| Q19–Q20 | Suspense/data fetching | Loading flow | Request, fallback, resolved UI | High |
| Q22–Q24 | Rendering | Rendering decision chart | CSR, SSR, SSG, ISR | High |
| Q27–Q28 | Caching | Cache layers/flow | Memoization, Data, Full Route, Router | High |
| Q29 | Validation | Validation flow | Client, server, database | High |
| Q31 | Zod + RHF | Validation flow | Form, resolver, schema, errors | High |
| Q34 | Server Actions | Form mutation flow | FormData, validate, save, revalidate | High |
| Q37–Q38 | Backend APIs | CRUD architecture | Client, route, HTTP methods, DB | High |
| Q39 | Auth and authorization | Decision flow | Authentication, permission, 401, 403 | High |
| Q41 | JWT | Sequence diagram | Login, token, verify, response | Medium |
| Q43 | Zustand | Store flow | Component, store, state, action | Medium |
| Q45 | Code splitting | Bundle flow | Initial bundle, dynamic chunk | Medium |
| Q49–Q50 | Proxy | Request flow | Matcher, next, redirect, rewrite | High |

## D. Important Syntax and API Sheet

| Purpose | Syntax / API |
|---|---|
| Internal navigation | `import Link from "next/link"` |
| Programmatic navigation | `useRouter` from `next/navigation` |
| Read dynamic params | `const { id } = await params` |
| Read query params in Route Handler | `new URL(request.url).searchParams` |
| Read request body | `await request.json()` |
| Server Component data | `await fetch(url)` |
| Parallel requests | `await Promise.all([...])` |
| Route loading | `loading.tsx` |
| Route error UI | `error.tsx` |
| Not found | `notFound()` |
| Local loading boundary | `<Suspense fallback={...}>` |
| Static route params | `generateStaticParams()` |
| Static metadata | `export const metadata` |
| Dynamic metadata | `generateMetadata()` |
| Time-based route revalidation | `export const revalidate = 3600` |
| Fetch revalidation | `next: { revalidate: 60 }` |
| Disable persistent fetch cache | `cache: "no-store"` |
| Prefer cached fetch | `cache: "force-cache"` |
| Revalidate route | `revalidatePath("/path")` |
| Revalidate tagged data | `revalidateTag("tag", "max")` |
| Redirect | `redirect("/path")` |
| Server Action module | `"use server"` |
| Client Component boundary | `"use client"` |
| Form action state | `useActionState(action, initialState)` |
| Pending transition | `useTransition()` |
| Image optimization | `Image` from `next/image` |
| Dynamic component | `dynamic()` from `next/dynamic` |
| Proxy convention | `proxy.ts` |
| Proxy path selection | `export const config = { matcher: [...] }` |

## E. Common Mistakes to Avoid

1. Writing `public/logo.png` in the browser URL. Correct URL: `/logo.png`.
2. Forgetting that `page.tsx` is needed to expose a route.
3. Assuming every folder in `app/` automatically becomes a page; special route files define the UI.
4. Using `useState`, `useEffect` or `onClick` in a Server Component without a Client Component boundary.
5. Adding `"use client"` to the entire application unnecessarily.
6. Forgetting to await `params` in current App Router examples.
7. Confusing `[...slug]` with `[[...slug]]`; only the optional catch-all matches the base path.
8. Using `<a>` for every internal navigation instead of Next.js `<Link>`.
9. Thinking a layout is the same as a page; a layout wraps child segments.
10. Assuming `fetch()` throws automatically for HTTP 404/500 responses; check `response.ok`.
11. Fetching independent requests sequentially when `Promise.all()` is suitable.
12. Treating `loading.tsx` as an error handler; use `error.tsx` for errors.
13. Treating client-side validation as security; always validate on the server.
14. Storing plain-text passwords; hash passwords using a suitable password-hashing algorithm.
15. Assuming a JWT is encrypted; a normal signed JWT payload is readable.
16. Treating authentication and authorization as the same concept.
17. Assuming a cookie's existence proves the user is authenticated; verify the session.
18. Using Route Handlers when a direct Server Action is simpler for a UI form mutation.
19. Forgetting correct HTTP status codes, especially `201`, `400`, `401`, `403` and `404`.
20. Assuming `robots.txt` protects private routes; it does not.
21. Assuming Proxy alone provides complete authorization; check permissions at the data-access boundary.
22. Adding diagrams that do not accurately represent the concept.

## F. Last-Minute Revision Checklist

- [ ] Define Next.js and explain four features.
- [ ] Explain library vs framework and React vs Next.js.
- [ ] Draw App Router folder structure and explain special files.
- [ ] Compare Pages Router and App Router.
- [ ] Explain static, dynamic, catch-all and optional catch-all routes.
- [ ] Explain `<Link>` and `useRouter()`.
- [ ] Draw root and nested layout structure.
- [ ] Differentiate Server and Client Components.
- [ ] Explain `"use client"` and serializable props.
- [ ] Explain `loading.tsx`, `error.tsx`, `not-found.tsx` and Suspense.
- [ ] Explain server and client data fetching and parallel requests.
- [ ] Compare CSR, SSR, SSG and ISR.
- [ ] Explain `generateStaticParams()`.
- [ ] Compare `revalidatePath()` and `revalidateTag()`.
- [ ] Draw the four caching layers.
- [ ] Explain client/server validation, React Hook Form and Zod.
- [ ] Explain Server Actions and `useActionState`.
- [ ] Explain Route Handlers and CRUD status codes.
- [ ] Compare Server Actions and Route Handlers.
- [ ] Differentiate authentication and authorization.
- [ ] Explain secure cookie options and session/JWT authentication.
- [ ] Explain local/global state and Zustand.
- [ ] Explain `next/image`, `next/font` and code splitting.
- [ ] Explain static/dynamic metadata, sitemap, robots and Open Graph.
- [ ] Explain Next.js 16 Proxy, matcher, redirect and rewrite.

---

## Exam Writing Strategy

**For a 3-mark answer:** Write a direct definition, add 2–4 important points, and include a short example or mini-table when useful.

**For a 6-mark answer:** Write a definition, explain the working/steps, include a labeled diagram, add a technically correct example, and finish with relevant benefits or a comparison.

**How to draw diagrams by hand:**
1. Use a ruler for boxes and keep the diagram compact.
2. Write a short title above it.
3. Label every box with the same terminology used in the answer.
4. Use arrows only where flow or direction matters.
5. Explain the diagram in one or two sentences.

> **Version note:** This guide follows current App Router conventions, including asynchronous `params` and the Next.js 16 `proxy.ts` convention. Some caching defaults and API signatures differ between major versions; follow the version installed in your course/lab environment if it differs.
