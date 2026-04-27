# Day 23 — TypeScript Essentials cho Angular Developer

> 🎯 **Mục tiêu**: Master TypeScript 5.9+ enough cho Angular: types, generics, narrowing, utility types, decorators.

⏱️ **Time budget**: 5-6 giờ

---

## 📚 Lý thuyết (90 min)

### 1. Type system fundamentals

```typescript
// Primitives
let name: string = "Alice";
let age: number = 30;
let active: boolean = true;
let id: bigint = 100n;

// Special
let n: null = null;
let u: undefined = undefined;
let v: void;        // function returns nothing
let nv: never;      // function never returns (throws/infinite)
let unk: unknown;   // safer than `any`
let a: any;         // ❌ avoid

// Arrays
let nums: number[] = [1, 2, 3];
let strs: Array<string> = ["a", "b"];

// Tuples (fixed length, fixed types)
let pair: [string, number] = ["age", 30];

// Object
let user: { id: number; name: string } = { id: 1, name: "Alice" };
```

### 2. `unknown` vs `any` — IMPORTANT

```typescript
let a: any = "hello";
a.foo.bar.baz();  // ✅ compiles, ❌ crashes runtime

let u: unknown = "hello";
u.toUpperCase();  // ❌ Compile error — must narrow first

if (typeof u === "string") {
    u.toUpperCase();  // ✅ now narrowed to string
}
```

**Rule**: never use `any`. Use `unknown` + narrow.

### 3. Type aliases vs interfaces

```typescript
// Type alias — anything (union, primitive, function, object)
type ID = string | number;
type User = { id: ID; name: string };
type Predicate<T> = (item: T) => boolean;

// Interface — only object shapes, but extendable
interface User {
    id: ID;
    name: string;
}
interface Admin extends User {
    permissions: string[];
}

// Interfaces can be merged (declaration merging)
interface User { email: string; }  // adds to User above

// Types cannot be re-declared
```

**Rule of thumb**:
- Public APIs / library types → **interface** (extensible)
- Unions, mapped types, function signatures → **type**
- Whatever your project convention is — pick & stick

### 4. Union & intersection

```typescript
type Status = "pending" | "active" | "deleted";  // string literal union

type WithId = { id: number };
type WithName = { name: string };
type Both = WithId & WithName;  // intersection: { id: number; name: string }

// Discriminated union — best pattern for variants
type Shape =
    | { kind: "circle"; radius: number }
    | { kind: "square"; size: number }
    | { kind: "rect"; width: number; height: number };

function area(s: Shape): number {
    switch (s.kind) {
        case "circle": return Math.PI * s.radius ** 2;
        case "square": return s.size ** 2;
        case "rect": return s.width * s.height;
        // exhaustiveness check
        default: const _: never = s; throw new Error("unreachable");
    }
}
```

### 5. Generics

```typescript
function identity<T>(x: T): T { return x; }
identity<string>("hello");  // explicit
identity(42);                // inferred as number

interface Repo<T, ID> {
    findById(id: ID): T | undefined;
    save(entity: T): T;
}

class UserRepo implements Repo<User, number> {
    findById(id: number): User | undefined { ... }
    save(user: User): User { ... }
}

// Constraints
function longest<T extends { length: number }>(a: T, b: T): T {
    return a.length >= b.length ? a : b;
}
longest("hello", "world");      // ✅
longest([1,2,3], [4,5]);        // ✅
longest(10, 20);                // ❌ number has no length
```

### 6. Utility types — bread & butter

```typescript
interface User {
    id: number;
    name: string;
    email: string;
    password: string;
}

type UserDto = Omit<User, "password">;          // { id, name, email }
type UserCreate = Omit<User, "id">;             // { name, email, password }
type UserUpdate = Partial<UserCreate>;          // all optional
type UserRequired = Required<Partial<User>>;    // all required again
type UserKeys = keyof User;                      // "id" | "name" | "email" | "password"
type UserPick = Pick<User, "id" | "name">;      // { id, name }
type UserReadonly = Readonly<User>;
type UserMap = Record<string, User>;
type EmailOnly = User["email"];                  // string (indexed access)

// ReturnType
function getUser() { return { id: 1, name: "Alice" }; }
type UserResult = ReturnType<typeof getUser>;    // { id: number; name: string }

// Awaited
type Result = Awaited<Promise<string>>;          // string
```

### 7. Narrowing techniques

```typescript
// typeof guard
if (typeof x === "string") { ... }

// instanceof
if (err instanceof HttpError) { ... }

// in operator
if ("admin" in user) { user.admin... }

// Custom type guard
function isUser(x: unknown): x is User {
    return typeof x === "object" && x !== null && "id" in x && "email" in x;
}

if (isUser(data)) {
    data.email;  // narrowed
}

// Assertion function
function assertString(x: unknown): asserts x is string {
    if (typeof x !== "string") throw new Error("not string");
}
```

### 8. TS 5.9 highlights

- **`using` declarations** (Resource Management)
- **`satisfies` operator** (preserves type while validating shape)
- **Stricter `--noUncheckedIndexedAccess`**
- **Better inference for generic constraints**

```typescript
// satisfies — verify shape but keep narrow type
const config = {
    server: { port: 8080 },
    db: { url: "postgres://..." }
} satisfies Record<string, Record<string, unknown>>;

config.server.port;  // ✅ still typed as number, not unknown
```

---

## 🧪 Code-along (90 min)

### Step 1: Strict tsconfig

```json
{
  "compilerOptions": {
    "target": "ES2024",
    "module": "preserve",
    "strict": true,
    "noImplicitAny": true,
    "strictNullChecks": true,
    "noUncheckedIndexedAccess": true,
    "noFallthroughCasesInSwitch": true,
    "noImplicitOverride": true,
    "exactOptionalPropertyTypes": true,
    "isolatedModules": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

→ Bật `strict: true` đáng bằng 50% techniques học hôm nay.

### Step 2: Domain model với discriminated unions

```typescript
type ApiResponse<T> =
    | { status: "loading" }
    | { status: "success"; data: T }
    | { status: "error"; error: { code: string; message: string } };

function render<T>(resp: ApiResponse<T>, formatter: (data: T) => string): string {
    switch (resp.status) {
        case "loading": return "...";
        case "success": return formatter(resp.data);
        case "error":   return `Error: ${resp.error.message}`;
    }
}
```

### Step 3: Generic Repository

```typescript
interface Entity {
    id: number;
}

class GenericRepo<T extends Entity> {
    private items = new Map<number, T>();

    save(entity: T): T {
        this.items.set(entity.id, entity);
        return entity;
    }

    findById(id: number): T | undefined {
        return this.items.get(id);
    }

    findAll(predicate?: (item: T) => boolean): T[] {
        const all = [...this.items.values()];
        return predicate ? all.filter(predicate) : all;
    }
}

interface Product extends Entity {
    name: string;
    price: number;
}

const repo = new GenericRepo<Product>();
repo.save({ id: 1, name: "Book", price: 100 });
const cheap = repo.findAll(p => p.price < 50);
```

### Step 4: Branded types — domain primitives

```typescript
type Brand<T, B> = T & { __brand: B };
type UserId = Brand<number, "UserId">;
type PostId = Brand<number, "PostId">;

function makeUserId(n: number): UserId {
    if (n <= 0) throw new Error("invalid");
    return n as UserId;
}

function getUser(id: UserId) { ... }

const uid = makeUserId(42);
const pid = makeUserId(7) as unknown as PostId; // forced

getUser(uid);    // ✅
getUser(pid);    // ❌ even though both are number underneath
getUser(42);     // ❌ raw number not allowed
```

### Step 5: Mapped types

```typescript
// Make all properties optional
type Optional<T> = { [K in keyof T]?: T[K] };

// Make properties readonly
type Frozen<T> = { readonly [K in keyof T]: T[K] };

// Pick string-keyed properties
type StringKeys<T> = { [K in keyof T]: T[K] extends string ? K : never }[keyof T];

interface User { id: number; name: string; email: string; }
type UserStringKeys = StringKeys<User>;  // "name" | "email"
```

---

## 🟢 Bài tập cơ bản (45 min)

1. **Type narrowing**: function nhận `unknown`, return summary string. Cases: string, number, Date, null.
2. **Discriminated union** cho Form state: `Idle | Submitting | Success | Failure`.
3. **Generic function** `groupBy<T, K extends string>(items: T[], keyFn: (i: T) => K): Record<K, T[]>`.

## 🟡 Bài tập trung bình (60 min)

**Type-safe API client**:
```typescript
type Endpoints = {
    "GET /users": { res: User[] };
    "GET /users/:id": { params: { id: number }; res: User };
    "POST /users": { body: CreateUser; res: User };
    "PUT /users/:id": { params: { id: number }; body: UpdateUser; res: User };
};

declare function api<E extends keyof Endpoints>(
    endpoint: E,
    opts: ...
): Promise<Endpoints[E]["res"]>;
```

Implement `api()` với type-safe params/body/response. Wrong endpoint or shape → compile error.

## 🔴 Bài tập nâng cao (90 min)

**Event emitter type-safe**:
```typescript
type Events = {
    "user.created": { userId: number };
    "post.published": { postId: number; authorId: number };
    "system.error": { message: string };
};

class TypedEmitter<E extends Record<string, any>> {
    on<K extends keyof E>(event: K, handler: (payload: E[K]) => void): void {...}
    emit<K extends keyof E>(event: K, payload: E[K]): void {...}
    off<K extends keyof E>(event: K, handler: (payload: E[K]) => void): void {...}
}

const emitter = new TypedEmitter<Events>();
emitter.on("user.created", ({ userId }) => ...);  // ✅ payload typed
emitter.emit("user.created", { userId: 1 });       // ✅
emitter.emit("user.created", { foo: 1 });          // ❌ wrong shape
emitter.emit("unknown.event", {});                 // ❌ no such event
```

---

## 🤖 AI Pair Programming Task

> **Prompt**: "Refactor this loosely-typed code to use TypeScript 5.9 best practices:
> - Replace `any` with `unknown` + narrowing OR proper types
> - Use discriminated unions for variants
> - Add utility types (Pick, Omit, Partial) where appropriate
> - Convert error throwing to typed Result pattern
> - Use `satisfies` for config objects
>
> [paste loose JS/TS code]
>
> Provide diff, explain each change."

Compare AI's solution with yours; có concept nào AI dùng mà bạn chưa biết?

---

## ✅ Self-check

- [ ] Phân biệt `any` vs `unknown`
- [ ] Discriminated union với exhaustiveness check
- [ ] Generic functions + constraints
- [ ] Utility types: `Pick`, `Omit`, `Partial`, `Required`, `Record`, `Readonly`
- [ ] Type narrowing: `typeof`, `instanceof`, `in`, custom guards
- [ ] `keyof`, indexed access
- [ ] Mapped types
- [ ] `satisfies` operator

## 📎 References

- TypeScript Handbook: https://www.typescriptlang.org/docs/handbook/intro.html
- "Total TypeScript" — Matt Pocock: https://www.totaltypescript.com/
- Type Challenges: https://github.com/type-challenges/type-challenges
- TS Cheat Sheets: https://www.typescriptlang.org/cheatsheets/

## 📝 Journal prompt

"Project Angular hiện tại có dùng `any` ở đâu? List 3 chỗ. Refactor 1 chỗ ngày mai dùng `unknown` + narrow hoặc proper type."
