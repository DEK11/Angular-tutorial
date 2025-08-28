# TypeScript Fundamentals for Angular

## Learning Objectives
By the end of this lesson, you will:
- Understand what TypeScript is and why it's used
- Know the key differences between TypeScript and JavaScript
- Use TypeScript's type system effectively
- Work with interfaces, classes, and modules
- Understand TypeScript features essential for Angular development
- Configure TypeScript for your projects

## 1. What is TypeScript?

TypeScript is a **superset of JavaScript** developed by Microsoft that adds static type checking and other features to JavaScript. It compiles down to plain JavaScript that runs anywhere JavaScript runs.

### Key Benefits:
- **Type Safety**: Catch errors at compile time, not runtime
- **Better IDE Support**: Enhanced autocomplete, refactoring, and navigation
- **Modern JavaScript Features**: Use latest ES6+ features with backwards compatibility
- **Object-Oriented Programming**: Classes, interfaces, inheritance, and more
- **Large-Scale Development**: Better tooling for big applications

### TypeScript vs JavaScript

| Feature | JavaScript | TypeScript |
|---------|------------|------------|
| **Type System** | Dynamic (runtime) | Static (compile-time) |
| **Error Detection** | Runtime errors | Compile-time errors |
| **IDE Support** | Basic | Rich (autocomplete, refactoring) |
| **Learning Curve** | Lower | Higher initially |
| **File Extension** | `.js` | `.ts` |
| **Compilation** | Not required | Compiles to JavaScript |

## 2. Basic Types

### Primitive Types

```typescript
// JavaScript
let message = "Hello World";
let count = 42;
let isActive = true;

// TypeScript - Explicit typing
let message: string = "Hello World";
let count: number = 42;
let isActive: boolean = true;

// TypeScript - Type inference (recommended)
let message = "Hello World";  // TypeScript infers string
let count = 42;               // TypeScript infers number
let isActive = true;          // TypeScript infers boolean
```

### Array Types

```typescript
// JavaScript
let numbers = [1, 2, 3, 4, 5];
let names = ["Alice", "Bob", "Charlie"];

// TypeScript
let numbers: number[] = [1, 2, 3, 4, 5];
let names: string[] = ["Alice", "Bob", "Charlie"];

// Alternative array syntax
let numbers: Array<number> = [1, 2, 3, 4, 5];
let names: Array<string> = ["Alice", "Bob", "Charlie"];

// Mixed types (not recommended, but possible)
let mixed: (string | number)[] = ["Alice", 1, "Bob", 2];
```

### Object Types

```typescript
// JavaScript
let user = {
  name: "John Doe",
  age: 30,
  email: "john@example.com"
};

// TypeScript - Inline type
let user: { name: string; age: number; email: string } = {
  name: "John Doe",
  age: 30,
  email: "john@example.com"
};

// TypeScript - Using interface (better approach)
interface User {
  name: string;
  age: number;
  email: string;
  isActive?: boolean; // Optional property
}

let user: User = {
  name: "John Doe",
  age: 30,
  email: "john@example.com"
  // isActive is optional, so we can omit it
};
```

### Function Types

```typescript
// JavaScript
function greet(name) {
  return "Hello, " + name;
}

function add(a, b) {
  return a + b;
}

// TypeScript
function greet(name: string): string {
  return "Hello, " + name;
}

function add(a: number, b: number): number {
  return a + b;
}

// Arrow functions
const greet = (name: string): string => {
  return "Hello, " + name;
};

const add = (a: number, b: number): number => a + b;

// Optional parameters
function greetOptional(name: string, title?: string): string {
  return title ? `Hello, ${title} ${name}` : `Hello, ${name}`;
}

// Default parameters
function greetDefault(name: string, title: string = "Mr."): string {
  return `Hello, ${title} ${name}`;
}
```

## 3. Advanced Types

### Union Types

```typescript
// A variable can be one of several types
let value: string | number;
value = "hello";    // ✅ Valid
value = 42;         // ✅ Valid
value = true;       // ❌ Error: boolean is not assignable

// Useful for function parameters
function formatValue(value: string | number): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  } else {
    return value.toFixed(2);
  }
}
```

### Literal Types

```typescript
// Only specific values are allowed
let status: "loading" | "success" | "error";
status = "loading";  // ✅ Valid
status = "pending";  // ❌ Error

// Useful for configuration
interface ApiConfig {
  method: "GET" | "POST" | "PUT" | "DELETE";
  format: "json" | "xml";
}
```

### Type Aliases

```typescript
// Create reusable type definitions
type UserId = string | number;
type UserRole = "admin" | "user" | "guest";

interface User {
  id: UserId;
  name: string;
  role: UserRole;
}

// Complex type aliases
type ApiResponse<T> = {
  data: T;
  status: number;
  message: string;
};

type UserResponse = ApiResponse<User>;
```

## 4. Interfaces vs Classes

### Interfaces (Contracts)

```typescript
// Interfaces define the shape of objects
interface Vehicle {
  brand: string;
  model: string;
  year: number;
  start(): void;
  stop(): void;
}

// Extending interfaces
interface Car extends Vehicle {
  doors: number;
  fuel: "gasoline" | "diesel" | "electric";
}

// Implementing interfaces in classes
class Tesla implements Car {
  brand = "Tesla";
  model = "Model 3";
  year = 2023;
  doors = 4;
  fuel = "electric" as const;

  start(): void {
    console.log("Tesla started silently");
  }

  stop(): void {
    console.log("Tesla stopped");
  }
}
```

### Classes

```typescript
// JavaScript class
class PersonJS {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }

  greet() {
    return `Hello, I'm ${this.name}`;
  }
}

// TypeScript class
class Person {
  // Property declarations with access modifiers
  private _id: string;
  public name: string;
  protected age: number;

  constructor(name: string, age: number) {
    this._id = Math.random().toString(36);
    this.name = name;
    this.age = age;
  }

  // Method with return type
  greet(): string {
    return `Hello, I'm ${this.name}`;
  }

  // Getter
  get id(): string {
    return this._id;
  }

  // Static method
  static createGuest(): Person {
    return new Person("Guest", 0);
  }
}

// Inheritance
class Employee extends Person {
  constructor(
    name: string,
    age: number,
    public department: string,
    private salary: number
  ) {
    super(name, age);
  }

  getDetails(): string {
    return `${this.greet()}, I work in ${this.department}`;
  }
}
```

## 5. Generics

Generics allow you to create reusable components that work with multiple types:

```typescript
// Generic function
function identity<T>(arg: T): T {
  return arg;
}

let result1 = identity<string>("hello");  // result1 is string
let result2 = identity<number>(42);       // result2 is number
let result3 = identity("hello");          // Type inferred as string

// Generic interface
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

interface User {
  id: number;
  name: string;
  email: string;
}

// Usage
const userResponse: ApiResponse<User> = {
  data: { id: 1, name: "John", email: "john@example.com" },
  status: 200,
  message: "Success"
};

const usersResponse: ApiResponse<User[]> = {
  data: [
    { id: 1, name: "John", email: "john@example.com" },
    { id: 2, name: "Jane", email: "jane@example.com" }
  ],
  status: 200,
  message: "Success"
};

// Generic class
class DataStore<T> {
  private items: T[] = [];

  add(item: T): void {
    this.items.push(item);
  }

  getAll(): T[] {
    return [...this.items];
  }

  findById<K extends keyof T>(key: K, value: T[K]): T | undefined {
    return this.items.find(item => item[key] === value);
  }
}

// Usage
const userStore = new DataStore<User>();
userStore.add({ id: 1, name: "John", email: "john@example.com" });
```

## 6. Modules and Imports

### ES6 Modules in TypeScript

```typescript
// math.ts - Exporting functions
export function add(a: number, b: number): number {
  return a + b;
}

export function multiply(a: number, b: number): number {
  return a * b;
}

// Default export
export default function subtract(a: number, b: number): number {
  return a - b;
}

// user.ts - Exporting interfaces and classes
export interface User {
  id: number;
  name: string;
  email: string;
}

export class UserService {
  private users: User[] = [];

  addUser(user: User): void {
    this.users.push(user);
  }

  getUsers(): User[] {
    return this.users;
  }
}

// app.ts - Importing
import subtract, { add, multiply } from './math';
import { User, UserService } from './user';

const result = add(5, 3);
const product = multiply(4, 6);
const difference = subtract(10, 4);

const userService = new UserService();
const newUser: User = {
  id: 1,
  name: "John Doe",
  email: "john@example.com"
};

userService.addUser(newUser);
```

## 7. Angular-Specific TypeScript Features

### Decorators

Decorators are heavily used in Angular:

```typescript
// Component decorator
@Component({
  selector: 'app-user',
  templateUrl: './user.component.html',
  styleUrls: ['./user.component.css']
})
export class UserComponent {
  @Input() user: User;           // Property decorator
  @Output() userClick = new EventEmitter<User>();

  @ViewChild('userForm') form: ElementRef;  // View query decorator

  onClick(): void {
    this.userClick.emit(this.user);
  }
}

// Service decorator
@Injectable({
  providedIn: 'root'
})
export class UserService {
  constructor(private http: HttpClient) {}

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users');
  }
}
```

### Observable Types

```typescript
import { Observable, Subject, BehaviorSubject } from 'rxjs';

interface Todo {
  id: string;
  title: string;
  completed: boolean;
}

@Injectable()
export class TodoService {
  private todosSubject = new BehaviorSubject<Todo[]>([]);
  public todos$: Observable<Todo[]> = this.todosSubject.asObservable();

  addTodo(todo: Partial<Todo>): void {
    const newTodo: Todo = {
      id: Date.now().toString(),
      title: todo.title || '',
      completed: false
    };

    const currentTodos = this.todosSubject.value;
    this.todosSubject.next([...currentTodos, newTodo]);
  }

  updateTodo(id: string, updates: Partial<Todo>): void {
    const currentTodos = this.todosSubject.value;
    const updatedTodos = currentTodos.map(todo =>
      todo.id === id ? { ...todo, ...updates } : todo
    );
    this.todosSubject.next(updatedTodos);
  }
}
```

## 8. TypeScript Configuration

### tsconfig.json

```json
{
  "compileOnSave": false,
  "compilerOptions": {
    "baseUrl": "./",
    "outDir": "./dist/out-tsc",
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "sourceMap": true,
    "declaration": false,
    "downlevelIteration": true,
    "experimentalDecorators": true,
    "moduleResolution": "node",
    "importHelpers": true,
    "target": "es2020",
    "module": "es2020",
    "lib": [
      "es2020",
      "dom"
    ]
  },
  "angularCompilerOptions": {
    "enableI18nLegacyMessageIdFormat": false,
    "strictInjectionParameters": true,
    "strictInputAccessModifiers": true,
    "strictTemplates": true
  }
}
```

### Important Compiler Options:

- **strict**: Enables all strict type checking options
- **noImplicitAny**: Raises error on expressions with implied `any` type
- **strictNullChecks**: Enables strict null checks
- **experimentalDecorators**: Required for Angular decorators
- **target**: Specify ECMAScript target version
- **module**: Specify module code generation

## 9. Common TypeScript Patterns in Angular

### Type Guards

```typescript
// Type guard function
function isUser(obj: any): obj is User {
  return obj && typeof obj.id === 'number' && typeof obj.name === 'string';
}

// Usage in component
@Component({...})
export class UserListComponent {
  handleUserData(data: unknown): void {
    if (isUser(data)) {
      // TypeScript now knows data is User type
      console.log(data.name); // ✅ No error
      console.log(data.email); // ✅ No error
    }
  }
}
```

### Utility Types

```typescript
// Partial - makes all properties optional
function updateUser(id: string, updates: Partial<User>): User {
  // Only update provided fields
  const existingUser = this.getUser(id);
  return { ...existingUser, ...updates };
}

// Pick - select specific properties
type UserSummary = Pick<User, 'id' | 'name'>;

// Omit - exclude specific properties
type CreateUserRequest = Omit<User, 'id'>;

// Record - create object type with specific keys
type UserRoles = Record<string, 'admin' | 'user' | 'guest'>;
const roles: UserRoles = {
  'user1': 'admin',
  'user2': 'user'
};
```

### Enums

```typescript
// Numeric enum
enum UserStatus {
  Inactive,
  Active,
  Suspended,
  Deleted
}

// String enum (preferred)
enum ApiEndpoints {
  USERS = '/api/users',
  POSTS = '/api/posts',
  COMMENTS = '/api/comments'
}

// Usage
class ApiService {
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(ApiEndpoints.USERS);
  }
}
```

## 10. Error Handling and Debugging

### Common TypeScript Errors

```typescript
// ❌ Error: Property 'length' does not exist on type 'number'
function getLength(value: string | number): number {
  return value.length; // Error!
}

// ✅ Fix: Use type guards
function getLength(value: string | number): number {
  if (typeof value === 'string') {
    return value.length; // TypeScript knows it's a string
  }
  return value.toString().length; // Convert number to string
}

// ❌ Error: Object is possibly 'null'
function processUser(user: User | null): string {
  return user.name; // Error if strictNullChecks is enabled
}

// ✅ Fix: Handle null case
function processUser(user: User | null): string {
  if (!user) {
    return 'Unknown user';
  }
  return user.name;
}

// Or use optional chaining (ES2020+)
function processUser(user: User | null): string {
  return user?.name ?? 'Unknown user';
}
```

### Type Assertions (Use Sparingly)

```typescript
// Sometimes you know more than TypeScript
let someValue: unknown = "this is a string";
let strLength: number = (someValue as string).length;

// Or using angle bracket syntax (not recommended in JSX/TSX)
let strLength2: number = (<string>someValue).length;

// Better approach: Type guards
function isString(value: unknown): value is string {
  return typeof value === 'string';
}

if (isString(someValue)) {
  let strLength = someValue.length; // TypeScript knows it's a string
}
```

## 11. Best Practices

### 1. Use Type Inference When Possible
```typescript
// ✅ Good - TypeScript can infer the type
let userName = "John Doe";
let userAge = 30;

// ❌ Unnecessary - types are obvious
let userName: string = "John Doe";
let userAge: number = 30;
```

### 2. Prefer Interfaces Over Type Aliases for Objects
```typescript
// ✅ Preferred for objects
interface User {
  id: number;
  name: string;
}

// ✅ Good for unions and primitives
type Status = "loading" | "success" | "error";
type UserId = string | number;
```

### 3. Use Readonly for Immutable Data
```typescript
interface ReadonlyUser {
  readonly id: number;
  readonly name: string;
  readonly createdAt: Date;
}

// Or make entire interface readonly
type ReadonlyUser2 = Readonly<User>;
```

### 4. Use Strict Mode
Always enable strict mode in your tsconfig.json:
```json
{
  "compilerOptions": {
    "strict": true
  }
}
```

### 5. Organize Types in Separate Files
```typescript
// types/user.types.ts
export interface User {
  id: number;
  name: string;
  email: string;
}

export interface CreateUserRequest {
  name: string;
  email: string;
}

export interface UpdateUserRequest {
  name?: string;
  email?: string;
}
```

## 12. Practice Exercises

### Exercise 1: Basic Types
Convert this JavaScript code to TypeScript with proper typing:

```javascript
// Convert this to TypeScript
function calculateTotal(items, taxRate) {
  let subtotal = 0;
  for (let item of items) {
    subtotal += item.price * item.quantity;
  }
  return subtotal * (1 + taxRate);
}

const order = [
  { name: "Laptop", price: 999.99, quantity: 1 },
  { name: "Mouse", price: 29.99, quantity: 2 }
];

const total = calculateTotal(order, 0.08);
```

### Exercise 2: Interfaces and Classes
Create a TypeScript class system for a simple blog:

```typescript
// Create interfaces for:
// - BlogPost (id, title, content, author, publishedAt, tags)
// - Author (id, name, email, bio)
// - Comment (id, content, author, postId, createdAt)

// Create classes for:
// - BlogService (methods: createPost, getPost, addComment, etc.)
// - AuthorService (methods: createAuthor, getAuthor, etc.)
```

### Exercise 3: Generics
Create a generic repository pattern:

```typescript
// Create a generic Repository<T> class with methods:
// - findById(id: string): T | undefined
// - findAll(): T[]
// - create(item: Omit<T, 'id'>): T
// - update(id: string, updates: Partial<T>): T | undefined
// - delete(id: string): boolean

// Use it with User and Post types
```

## 13. Key Takeaways

### Why TypeScript with Angular?
1. **Early Error Detection**: Catch bugs during development, not in production
2. **Better Refactoring**: Rename, move, and modify code safely
3. **Enhanced IDE Experience**: Better autocomplete and IntelliSense
4. **Team Collaboration**: Types serve as documentation
5. **Scalability**: Easier to maintain large codebases

### JavaScript vs TypeScript Summary:

| Aspect | JavaScript | TypeScript |
|--------|------------|------------|
| **Types** | Dynamic, runtime | Static, compile-time |
| **Errors** | Found at runtime | Found at compile-time |
| **IDE Support** | Basic | Rich (autocomplete, refactoring) |
| **Refactoring** | Manual, error-prone | Automated, safe |
| **Documentation** | Comments only | Built-in through types |
| **Learning** | Easier start | Steeper curve, better long-term |

### Essential TypeScript for Angular:
- **Interfaces**: Define component inputs/outputs
- **Classes**: Create services and components
- **Generics**: Type-safe HTTP responses
- **Decorators**: Angular's dependency injection
- **Observables**: Reactive programming patterns

## What's Next?

Now that you understand TypeScript fundamentals, you're ready to:
1. **Dive into Angular**: Start with [Lesson 1: Getting Started](lesson-1-getting-started.md)
2. **Practice TypeScript**: Try the exercises above
3. **Explore Advanced Features**: Conditional types, mapped types, template literals

TypeScript might seem complex initially, but it makes Angular development much more enjoyable and productive! 🚀

---

**Ready to start building with Angular and TypeScript? Continue to [Lesson 1: Getting Started](lesson-1-getting-started.md)** 📖
