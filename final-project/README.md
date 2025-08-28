# Final Project: Todo Management Application

## 🎯 Project Overview

Congratulations on reaching the final project! You'll now build a complete **Todo Management Application** that incorporates everything you've learned throughout the course:

- ✅ Component architecture and data binding
- ✅ Event handling and user interactions
- ✅ Services and dependency injection
- ✅ HTTP client for API simulation
- ✅ Routing and navigation
- ✅ Modern, responsive UI design

## 🚀 What You'll Build

A fully functional todo application with:

### Core Features
- **Add new todos** with priority levels
- **Mark todos as complete/incomplete**
- **Edit existing todos** inline
- **Delete todos** with confirmation
- **Filter todos** by status (All, Active, Completed)
- **Search todos** by text
- **Persistent storage** using localStorage

### Advanced Features
- **Category management** (Work, Personal, Shopping, etc.)
- **Due date tracking** with visual indicators
- **Statistics dashboard** showing productivity metrics
- **Dark/Light theme toggle**
- **Responsive design** for mobile and desktop

### Technical Implementation
- **TypeScript interfaces and types** for type safety
- **Multiple routes** for different views
- **Service-based architecture** for data management
- **Component communication** between parent and child components
- **Custom pipes** for data transformation
- **Form validation** for user input
- **Error handling** and user feedback
- **Generic types** for reusable code

## 📁 Project Structure

```
src/
├── app/
│   ├── components/
│   │   ├── todo-list/
│   │   ├── todo-item/
│   │   ├── add-todo/
│   │   ├── dashboard/
│   │   ├── settings/
│   │   └── header/
│   ├── services/
│   │   ├── todo.service.ts
│   │   ├── category.service.ts
│   │   └── theme.service.ts
│   ├── models/
│   │   ├── todo.model.ts
│   │   └── category.model.ts
│   ├── pipes/
│   │   └── filter.pipe.ts
│   └── guards/
│       └── unsaved-changes.guard.ts
```

## 🛠️ Setup Instructions

### Step 1: Create the Project
```bash
cd /Users/debasish.kaushik/Desktop/claude_temp/final-project
ng new todo-app --routing --style=scss
cd todo-app
```

### Step 2: Install Dependencies
```bash
npm install @angular/material @angular/cdk
# Optional: for icons
npm install @angular/material-icons
```

### Step 3: Generate Components and Services
```bash
# Components
ng g c components/header
ng g c components/todo-list
ng g c components/todo-item
ng g c components/add-todo
ng g c components/dashboard
ng g c components/settings

# Services
ng g s services/todo
ng g s services/category
ng g s services/theme

# Models (create manually)
mkdir src/app/models
touch src/app/models/todo.model.ts
touch src/app/models/category.model.ts

# Pipes
ng g p pipes/filter
```

## 📋 Implementation Guide

### Step 1: Define Data Models

#### Todo Model
```typescript
// src/app/models/todo.model.ts
export interface Todo {
  id: string;
  title: string;
  description?: string;
  completed: boolean;
  priority: 'low' | 'medium' | 'high';
  category: string;
  dueDate?: Date;
  createdAt: Date;
  updatedAt: Date;
}

export interface TodoStats {
  total: number;
  completed: number;
  active: number;
  overdue: number;
}
```

#### Category Model
```typescript
// src/app/models/category.model.ts
export interface Category {
  id: string;
  name: string;
  color: string;
  icon?: string;
}
```

### Step 2: Build the Todo Service

```typescript
// src/app/services/todo.service.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';
import { Todo, TodoStats } from '../models/todo.model';

@Injectable({
  providedIn: 'root'
})
export class TodoService {
  private readonly STORAGE_KEY = 'todos';
  private todosSubject = new BehaviorSubject<Todo[]>([]);
  public todos$ = this.todosSubject.asObservable();

  constructor() {
    this.loadTodos();
  }

  private loadTodos(): void {
    const saved = localStorage.getItem(this.STORAGE_KEY);
    if (saved) {
      try {
        const todos = JSON.parse(saved);
        this.todosSubject.next(todos);
      } catch (error) {
        console.error('Error loading todos:', error);
        this.todosSubject.next([]);
      }
    }
  }

  private saveTodos(todos: Todo[]): void {
    localStorage.setItem(this.STORAGE_KEY, JSON.stringify(todos));
    this.todosSubject.next(todos);
  }

  getTodos(): Observable<Todo[]> {
    return this.todos$;
  }

  addTodo(todoData: Partial<Todo>): void {
    const currentTodos = this.todosSubject.value;
    const newTodo: Todo = {
      id: this.generateId(),
      title: todoData.title || '',
      description: todoData.description || '',
      completed: false,
      priority: todoData.priority || 'medium',
      category: todoData.category || 'general',
      dueDate: todoData.dueDate,
      createdAt: new Date(),
      updatedAt: new Date()
    };

    const updatedTodos = [...currentTodos, newTodo];
    this.saveTodos(updatedTodos);
  }

  updateTodo(id: string, updates: Partial<Todo>): void {
    const currentTodos = this.todosSubject.value;
    const updatedTodos = currentTodos.map(todo =>
      todo.id === id
        ? { ...todo, ...updates, updatedAt: new Date() }
        : todo
    );
    this.saveTodos(updatedTodos);
  }

  deleteTodo(id: string): void {
    const currentTodos = this.todosSubject.value;
    const updatedTodos = currentTodos.filter(todo => todo.id !== id);
    this.saveTodos(updatedTodos);
  }

  toggleTodo(id: string): void {
    const currentTodos = this.todosSubject.value;
    const todo = currentTodos.find(t => t.id === id);
    if (todo) {
      this.updateTodo(id, { completed: !todo.completed });
    }
  }

  getStats(): Observable<TodoStats> {
    return new Observable(observer => {
      this.todos$.subscribe(todos => {
        const now = new Date();
        const stats: TodoStats = {
          total: todos.length,
          completed: todos.filter(t => t.completed).length,
          active: todos.filter(t => !t.completed).length,
          overdue: todos.filter(t =>
            !t.completed &&
            t.dueDate &&
            new Date(t.dueDate) < now
          ).length
        };
        observer.next(stats);
      });
    });
  }

  private generateId(): string {
    return Date.now().toString(36) + Math.random().toString(36).substr(2);
  }

  clearCompleted(): void {
    const currentTodos = this.todosSubject.value;
    const activeTodos = currentTodos.filter(todo => !todo.completed);
    this.saveTodos(activeTodos);
  }

  importTodos(todos: Todo[]): void {
    this.saveTodos(todos);
  }

  exportTodos(): Todo[] {
    return this.todosSubject.value;
  }
}
```

### Step 3: Main App Component

```typescript
// src/app/app.component.ts
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `
    <div class="app" [class.dark-theme]="isDarkTheme">
      <app-header 
        (themeToggle)="toggleTheme()"
        [isDarkTheme]="isDarkTheme">
      </app-header>
      
      <main class="main-content">
        <router-outlet></router-outlet>
      </main>
    </div>
  `,
  styles: [`
    .app {
      min-height: 100vh;
      transition: background-color 0.3s ease;
      background: #f5f5f5;
    }

    .app.dark-theme {
      background: #121212;
      color: #ffffff;
    }

    .main-content {
      padding-top: 70px; /* Account for fixed header */
      min-height: calc(100vh - 70px);
    }
  `]
})
export class AppComponent {
  isDarkTheme = false;

  constructor() {
    // Load theme preference
    this.isDarkTheme = localStorage.getItem('theme') === 'dark';
  }

  toggleTheme(): void {
    this.isDarkTheme = !this.isDarkTheme;
    localStorage.setItem('theme', this.isDarkTheme ? 'dark' : 'light');
  }
}
```

### Step 4: Todo List Component

```typescript
// src/app/components/todo-list/todo-list.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { TodoService } from '../../services/todo.service';
import { Todo } from '../../models/todo.model';
import { Subject, takeUntil, combineLatest } from 'rxjs';

@Component({
  selector: 'app-todo-list',
  template: `
    <div class="todo-list-container">
      <div class="controls">
        <div class="search-bar">
          <input 
            [(ngModel)]="searchTerm"
            (input)="onSearchChange()"
            placeholder="Search todos..."
            class="search-input">
        </div>

        <div class="filters">
          <button 
            *ngFor="let filter of filters"
            (click)="setFilter(filter.value)"
            [class.active]="currentFilter === filter.value"
            class="filter-btn">
            {{ filter.label }}
          </button>
        </div>

        <div class="sort-controls">
          <select [(ngModel)]="sortBy" (change)="onSortChange()" class="sort-select">
            <option value="createdAt">Date Created</option>
            <option value="dueDate">Due Date</option>
            <option value="priority">Priority</option>
            <option value="title">Title</option>
          </select>
        </div>
      </div>

      <app-add-todo (todoAdded)="onTodoAdded()"></app-add-todo>

      <div class="todos" *ngIf="filteredTodos.length > 0">
        <app-todo-item
          *ngFor="let todo of filteredTodos; trackBy: trackByFn"
          [todo]="todo"
          (toggle)="onToggle($event)"
          (delete)="onDelete($event)"
          (edit)="onEdit($event)">
        </app-todo-item>
      </div>

      <div *ngIf="filteredTodos.length === 0" class="no-todos">
        <div class="no-todos-content">
          <h3>No todos found</h3>
          <p>{{ getNoTodosMessage() }}</p>
        </div>
      </div>

      <div class="bulk-actions" *ngIf="todos.length > 0">
        <button (click)="clearCompleted()" class="clear-completed-btn">
          Clear Completed ({{ completedCount }})
        </button>
      </div>
    </div>
  `,
  styles: [`
    .todo-list-container {
      max-width: 800px;
      margin: 0 auto;
      padding: 20px;
    }

    .controls {
      background: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      margin-bottom: 20px;
    }

    .search-bar {
      margin-bottom: 15px;
    }

    .search-input {
      width: 100%;
      padding: 12px;
      border: 2px solid #e0e0e0;
      border-radius: 8px;
      font-size: 16px;
      transition: border-color 0.3s;
    }

    .search-input:focus {
      outline: none;
      border-color: #007bff;
    }

    .filters {
      display: flex;
      gap: 10px;
      margin-bottom: 15px;
      flex-wrap: wrap;
    }

    .filter-btn {
      padding: 8px 16px;
      border: 2px solid #e0e0e0;
      background: white;
      border-radius: 20px;
      cursor: pointer;
      transition: all 0.3s;
    }

    .filter-btn:hover {
      background: #f0f0f0;
    }

    .filter-btn.active {
      background: #007bff;
      border-color: #007bff;
      color: white;
    }

    .sort-select {
      padding: 8px 12px;
      border: 2px solid #e0e0e0;
      border-radius: 6px;
      background: white;
    }

    .todos {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .no-todos {
      text-align: center;
      padding: 60px 20px;
      background: white;
      border-radius: 12px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    }

    .no-todos-content h3 {
      color: #666;
      margin-bottom: 10px;
    }

    .no-todos-content p {
      color: #999;
    }

    .bulk-actions {
      text-align: center;
      margin-top: 20px;
    }

    .clear-completed-btn {
      padding: 10px 20px;
      background: #dc3545;
      color: white;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      transition: background-color 0.3s;
    }

    .clear-completed-btn:hover {
      background: #c82333;
    }

    .dark-theme .controls,
    .dark-theme .no-todos {
      background: #2d2d2d;
      color: white;
    }

    .dark-theme .search-input,
    .dark-theme .sort-select {
      background: #404040;
      border-color: #555;
      color: white;
    }

    .dark-theme .filter-btn {
      background: #404040;
      border-color: #555;
      color: white;
    }

    .dark-theme .filter-btn:hover {
      background: #4a4a4a;
    }
  `]
})
export class TodoListComponent implements OnInit, OnDestroy {
  todos: Todo[] = [];
  filteredTodos: Todo[] = [];
  searchTerm = '';
  currentFilter: 'all' | 'active' | 'completed' = 'all';
  sortBy: 'createdAt' | 'dueDate' | 'priority' | 'title' = 'createdAt';
  
  filters = [
    { label: 'All', value: 'all' as const },
    { label: 'Active', value: 'active' as const },
    { label: 'Completed', value: 'completed' as const }
  ];

  private destroy$ = new Subject<void>();

  get completedCount(): number {
    return this.todos.filter(todo => todo.completed).length;
  }

  constructor(private todoService: TodoService) {}

  ngOnInit(): void {
    this.todoService.getTodos()
      .pipe(takeUntil(this.destroy$))
      .subscribe(todos => {
        this.todos = todos;
        this.filterAndSortTodos();
      });
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }

  trackByFn(index: number, todo: Todo): string {
    return todo.id;
  }

  onSearchChange(): void {
    this.filterAndSortTodos();
  }

  setFilter(filter: 'all' | 'active' | 'completed'): void {
    this.currentFilter = filter;
    this.filterAndSortTodos();
  }

  onSortChange(): void {
    this.filterAndSortTodos();
  }

  private filterAndSortTodos(): void {
    let filtered = [...this.todos];

    // Apply text search
    if (this.searchTerm) {
      const search = this.searchTerm.toLowerCase();
      filtered = filtered.filter(todo =>
        todo.title.toLowerCase().includes(search) ||
        (todo.description && todo.description.toLowerCase().includes(search))
      );
    }

    // Apply status filter
    switch (this.currentFilter) {
      case 'active':
        filtered = filtered.filter(todo => !todo.completed);
        break;
      case 'completed':
        filtered = filtered.filter(todo => todo.completed);
        break;
    }

    // Apply sorting
    filtered.sort((a, b) => {
      switch (this.sortBy) {
        case 'title':
          return a.title.localeCompare(b.title);
        case 'priority':
          const priorityOrder = { high: 3, medium: 2, low: 1 };
          return priorityOrder[b.priority] - priorityOrder[a.priority];
        case 'dueDate':
          if (!a.dueDate && !b.dueDate) return 0;
          if (!a.dueDate) return 1;
          if (!b.dueDate) return -1;
          return new Date(a.dueDate).getTime() - new Date(b.dueDate).getTime();
        case 'createdAt':
        default:
          return new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime();
      }
    });

    this.filteredTodos = filtered;
  }

  onToggle(id: string): void {
    this.todoService.toggleTodo(id);
  }

  onDelete(id: string): void {
    if (confirm('Are you sure you want to delete this todo?')) {
      this.todoService.deleteTodo(id);
    }
  }

  onEdit(todo: { id: string; updates: Partial<Todo> }): void {
    this.todoService.updateTodo(todo.id, todo.updates);
  }

  onTodoAdded(): void {
    // Refresh the view when a new todo is added
    this.filterAndSortTodos();
  }

  clearCompleted(): void {
    if (this.completedCount > 0 && 
        confirm(`Are you sure you want to delete ${this.completedCount} completed todos?`)) {
      this.todoService.clearCompleted();
    }
  }

  getNoTodosMessage(): string {
    if (this.searchTerm) {
      return `No todos found matching "${this.searchTerm}"`;
    }
    
    switch (this.currentFilter) {
      case 'active':
        return 'No active todos. Great job!';
      case 'completed':
        return 'No completed todos yet.';
      default:
        return 'No todos yet. Add your first todo above!';
    }
  }
}
```

## 🎨 Styling Guide

Create beautiful, modern styles using SCSS:

```scss
// src/styles.scss
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  line-height: 1.6;
  color: #333;
}

.dark-theme {
  background: #121212;
  color: #ffffff;
}

// Add smooth transitions for theme switching
* {
  transition: background-color 0.3s ease, color 0.3s ease, border-color 0.3s ease;
}

// Custom scrollbar
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #f1f1f1;
}

::-webkit-scrollbar-thumb {
  background: #c1c1c1;
  border-radius: 4px;
}

.dark-theme ::-webkit-scrollbar-track {
  background: #2d2d2d;
}

.dark-theme ::-webkit-scrollbar-thumb {
  background: #555;
}
```

## 🧪 Testing Your Application

Testing is crucial for ensuring your Todo application works correctly and handles edge cases. Follow [Lesson 5: Testing](../lessons/lesson-5-testing.md) for comprehensive testing guidance.

### Manual Testing Checklist

- [ ] Add a new todo
- [ ] Mark todo as complete/incomplete
- [ ] Edit todo inline
- [ ] Delete todo
- [ ] Search functionality works
- [ ] Filter by status works
- [ ] Sorting works
- [ ] Theme toggle works
- [ ] Data persists on page reload
- [ ] Responsive design works on mobile

### Unit Testing Examples

```typescript
// todo.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { TodoService } from './services/todo.service';

describe('TodoService', () => {
  let service: TodoService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(TodoService);
    localStorage.clear();
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should add a todo', () => {
    const todoData = {
      title: 'Test Todo',
      description: 'Test Description'
    };

    service.addTodo(todoData);
    
    service.getTodos().subscribe(todos => {
      expect(todos.length).toBe(1);
      expect(todos[0].title).toBe('Test Todo');
    });
  });

  it('should toggle todo completion', () => {
    service.addTodo({ title: 'Test Todo' });
    
    service.getTodos().subscribe(todos => {
      const todoId = todos[0].id;
      service.toggleTodo(todoId);
      
      service.getTodos().subscribe(updatedTodos => {
        expect(updatedTodos[0].completed).toBe(true);
      });
    });
  });

  it('should filter todos correctly', () => {
    service.addTodo({ title: 'Active Todo' });
    service.addTodo({ title: 'Completed Todo' });
    
    service.getTodos().subscribe(todos => {
      service.toggleTodo(todos[1].id);
      
      service.getStats().subscribe(stats => {
        expect(stats.active).toBe(1);
        expect(stats.completed).toBe(1);
      });
    });
  });
});
```

### Component Testing Example

```typescript
// todo-list.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { FormsModule } from '@angular/forms';
import { of } from 'rxjs';
import { TodoListComponent } from './todo-list.component';
import { TodoService } from '../services/todo.service';

describe('TodoListComponent', () => {
  let component: TodoListComponent;
  let fixture: ComponentFixture<TodoListComponent>;
  let mockTodoService: jasmine.SpyObj<TodoService>;

  beforeEach(async () => {
    const spy = jasmine.createSpyObj('TodoService', ['getTodos', 'addTodo']);

    await TestBed.configureTestingModule({
      declarations: [TodoListComponent],
      imports: [FormsModule],
      providers: [{ provide: TodoService, useValue: spy }]
    }).compileComponents();

    fixture = TestBed.createComponent(TodoListComponent);
    component = fixture.componentInstance;
    mockTodoService = TestBed.inject(TodoService) as jasmine.SpyObj<TodoService>;
  });

  it('should display todos', () => {
    const mockTodos = [
      { id: '1', title: 'Test Todo', completed: false }
    ];
    
    mockTodoService.getTodos.and.returnValue(of(mockTodos));
    component.ngOnInit();
    fixture.detectChanges();

    expect(component.todos).toEqual(mockTodos);
    expect(fixture.nativeElement.textContent).toContain('Test Todo');
  });
});
```

### E2E Testing with Cypress

```bash
# Install Cypress
npm install --save-dev cypress

# Create E2E tests
npx cypress open
```

```typescript
// cypress/e2e/todo-app.cy.ts
describe('Todo App E2E', () => {
  beforeEach(() => {
    cy.visit('/');
    cy.clearLocalStorage();
  });

  it('should add and complete todos', () => {
    // Add todo
    cy.get('[data-cy="todo-input"]').type('New Test Todo');
    cy.get('[data-cy="add-btn"]').click();

    // Verify todo added
    cy.get('[data-cy="todo-item"]').should('contain', 'New Test Todo');

    // Complete todo
    cy.get('[data-cy="todo-checkbox"]').click();
    cy.get('[data-cy="todo-item"]').should('have.class', 'completed');

    // Filter completed
    cy.get('[data-cy="filter-completed"]').click();
    cy.get('[data-cy="todo-item"]').should('have.length', 1);
  });

  it('should persist todos after reload', () => {
    cy.get('[data-cy="todo-input"]').type('Persistent Todo');
    cy.get('[data-cy="add-btn"]').click();
    
    cy.reload();
    cy.get('[data-cy="todo-item"]').should('contain', 'Persistent Todo');
  });
});
```

### Testing Commands

```bash
# Run unit tests
ng test

# Run tests with coverage
ng test --code-coverage --watch=false

# Run E2E tests
npx cypress run

# Run specific test file
ng test --include='**/todo.service.spec.ts'
```

## 🎉 Completion Checklist

### Core Features ✅
- [ ] Todo CRUD operations (Create, Read, Update, Delete)
- [ ] Mark todos as complete/incomplete
- [ ] Search todos by text
- [ ] Filter todos by status
- [ ] Sort todos by different criteria
- [ ] Persistent storage with localStorage

### Advanced Features ✅
- [ ] Priority levels (High, Medium, Low)
- [ ] Due date tracking
- [ ] Category management
- [ ] Dark/Light theme toggle
- [ ] Statistics dashboard
- [ ] Bulk operations (clear completed)
- [ ] Responsive design

### Code Quality ✅
- [ ] TypeScript interfaces for type safety
- [ ] Service-based architecture
- [ ] Component separation of concerns
- [ ] Error handling
- [ ] Memory leak prevention (unsubscribe)
- [ ] Accessibility considerations
- [ ] Unit tests for services and components
- [ ] E2E tests for critical user flows

### User Experience ✅
- [ ] Smooth animations and transitions
- [ ] Loading states
- [ ] Confirmation dialogs for destructive actions
- [ ] Empty states with helpful messages
- [ ] Keyboard navigation support

## 🎓 Congratulations!

You've successfully completed the Angular Introduction Course by building a full-featured Todo Management Application! 

### What You've Accomplished:
- ✅ Mastered Angular fundamentals
- ✅ Built a real-world application
- ✅ Learned best practices and patterns
- ✅ Gained hands-on experience with modern web development

### Next Steps:
1. **Deploy your app**: Try Netlify, Vercel, or GitHub Pages
2. **Add more features**: User authentication, cloud sync, teams
3. **Learn advanced topics**: NgRx for state management, Angular Material
4. **Build more projects**: E-commerce site, blog, dashboard

### Keep Learning:
- Explore Angular Material for professional UI components
- Learn about Progressive Web Apps (PWA)
- Study advanced RxJS operators
- Consider learning backend development with Node.js/Express

You're now ready to build amazing web applications with Angular! 🚀
