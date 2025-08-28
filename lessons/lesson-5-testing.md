# Lesson 5: Testing Angular Applications

## Learning Objectives
By the end of this lesson, you will:
- Understand the importance of testing in Angular applications
- Write unit tests for components using Jasmine and Karma
- Test services and dependency injection
- Mock dependencies and HTTP requests
- Write integration tests
- Set up end-to-end (E2E) tests
- Follow testing best practices and patterns

## 1. Why Testing Matters

Testing ensures:
- **Code reliability**: Catch bugs before users do
- **Confidence in changes**: Refactor without fear
- **Documentation**: Tests describe how code should work
- **Better design**: Testable code is usually better structured
- **Team collaboration**: Tests communicate intent to other developers

## 2. Angular Testing Overview

Angular comes with a complete testing setup:

### Testing Tools
- **Jasmine**: Testing framework (describe, it, expect)
- **Karma**: Test runner for unit tests
- **Angular Testing Utilities**: TestBed, ComponentFixture, etc.
- **Protractor/Cypress**: End-to-end testing (we'll use Cypress)

### Test Types
1. **Unit Tests**: Test individual components, services, pipes
2. **Integration Tests**: Test component interactions
3. **E2E Tests**: Test complete user workflows

## 3. Unit Testing Components

### Basic Component Test Structure

```typescript
// user-profile.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
import { UserProfileComponent } from './user-profile.component';

describe('UserProfileComponent', () => {
  let component: UserProfileComponent;
  let fixture: ComponentFixture<UserProfileComponent>;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [UserProfileComponent],
      imports: [FormsModule] // Import required modules
    }).compileComponents();

    fixture = TestBed.createComponent(UserProfileComponent);
    component = fixture.componentInstance;
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should have default user name', () => {
    expect(component.userName).toBe('');
  });

  it('should display user name in template', () => {
    // Arrange
    component.userName = 'John Doe';
    fixture.detectChanges(); // Trigger change detection

    // Act & Assert
    const compiled = fixture.nativeElement;
    expect(compiled.querySelector('h2').textContent).toContain('John Doe');
  });

  it('should update user name on input', () => {
    // Arrange
    const input = fixture.debugElement.query(By.css('input[name="userName"]'));
    const inputElement = input.nativeElement;

    // Act
    inputElement.value = 'Jane Smith';
    inputElement.dispatchEvent(new Event('input'));
    fixture.detectChanges();

    // Assert
    expect(component.userName).toBe('Jane Smith');
  });

  it('should call saveProfile when save button is clicked', () => {
    // Arrange
    spyOn(component, 'saveProfile');
    const button = fixture.debugElement.query(By.css('.save-btn'));

    // Act
    button.nativeElement.click();

    // Assert
    expect(component.saveProfile).toHaveBeenCalled();
  });

  it('should emit profileUpdated event when profile is saved', () => {
    // Arrange
    spyOn(component.profileUpdated, 'emit');
    component.userName = 'Test User';
    component.userEmail = 'test@example.com';

    // Act
    component.saveProfile();

    // Assert
    expect(component.profileUpdated.emit).toHaveBeenCalledWith({
      name: 'Test User',
      email: 'test@example.com'
    });
  });
});
```

### Testing Component with Dependencies

```typescript
// todo-list.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { TodoListComponent } from './todo-list.component';
import { TodoService } from '../services/todo.service';

describe('TodoListComponent', () => {
  let component: TodoListComponent;
  let fixture: ComponentFixture<TodoListComponent>;
  let todoService: jasmine.SpyObj<TodoService>;

  // Mock data
  const mockTodos = [
    { id: '1', title: 'Test Todo 1', completed: false },
    { id: '2', title: 'Test Todo 2', completed: true }
  ];

  beforeEach(async () => {
    // Create spy object for TodoService
    const spy = jasmine.createSpyObj('TodoService', [
      'getTodos', 'addTodo', 'updateTodo', 'deleteTodo'
    ]);

    await TestBed.configureTestingModule({
      declarations: [TodoListComponent],
      providers: [
        { provide: TodoService, useValue: spy }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(TodoListComponent);
    component = fixture.componentInstance;
    todoService = TestBed.inject(TodoService) as jasmine.SpyObj<TodoService>;
  });

  it('should load todos on init', () => {
    // Arrange
    todoService.getTodos.and.returnValue(of(mockTodos));

    // Act
    component.ngOnInit();

    // Assert
    expect(todoService.getTodos).toHaveBeenCalled();
    expect(component.todos).toEqual(mockTodos);
  });

  it('should add new todo', () => {
    // Arrange
    const newTodo = { title: 'New Todo', completed: false };
    todoService.addTodo.and.returnValue(of({ id: '3', ...newTodo }));

    // Act
    component.addTodo(newTodo);

    // Assert
    expect(todoService.addTodo).toHaveBeenCalledWith(newTodo);
  });

  it('should filter completed todos', () => {
    // Arrange
    component.todos = mockTodos;

    // Act
    const completedTodos = component.getCompletedTodos();

    // Assert
    expect(completedTodos.length).toBe(1);
    expect(completedTodos[0].completed).toBe(true);
  });

  it('should display correct number of todos', () => {
    // Arrange
    component.todos = mockTodos;
    fixture.detectChanges();

    // Act
    const todoElements = fixture.debugElement.queryAll(By.css('.todo-item'));

    // Assert
    expect(todoElements.length).toBe(2);
  });
});
```

## 4. Testing Services

### Basic Service Testing

```typescript
// todo.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { TodoService } from './todo.service';
import { Todo } from '../models/todo.model';

describe('TodoService', () => {
  let service: TodoService;
  let httpMock: HttpTestingController;

  const mockTodos: Todo[] = [
    { 
      id: '1', 
      title: 'Test Todo 1', 
      completed: false, 
      priority: 'medium',
      category: 'work',
      createdAt: new Date(),
      updatedAt: new Date()
    },
    { 
      id: '2', 
      title: 'Test Todo 2', 
      completed: true,
      priority: 'high',
      category: 'personal',
      createdAt: new Date(),
      updatedAt: new Date()
    }
  ];

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [TodoService]
    });
    
    service = TestBed.inject(TodoService);
    httpMock = TestBed.inject(HttpTestingController);
    
    // Clear localStorage before each test
    localStorage.clear();
  });

  afterEach(() => {
    httpMock.verify(); // Verify no outstanding HTTP requests
    localStorage.clear();
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should load todos from localStorage on init', () => {
    // Arrange
    localStorage.setItem('todos', JSON.stringify(mockTodos));
    
    // Act
    const newService = new TodoService();
    
    // Assert
    newService.getTodos().subscribe(todos => {
      expect(todos).toEqual(mockTodos);
    });
  });

  it('should add todo and save to localStorage', () => {
    // Arrange
    const newTodoData = {
      title: 'New Todo',
      description: 'Test description',
      priority: 'low' as const
    };

    // Act
    service.addTodo(newTodoData);

    // Assert
    service.getTodos().subscribe(todos => {
      expect(todos.length).toBe(1);
      expect(todos[0].title).toBe('New Todo');
      expect(todos[0].id).toBeDefined();
      
      // Check localStorage
      const saved = JSON.parse(localStorage.getItem('todos') || '[]');
      expect(saved.length).toBe(1);
    });
  });

  it('should update todo correctly', () => {
    // Arrange
    service.addTodo({ title: 'Original Title' });
    
    service.getTodos().subscribe(todos => {
      const todoId = todos[0].id;
      
      // Act
      service.updateTodo(todoId, { title: 'Updated Title', completed: true });
      
      // Assert
      service.getTodos().subscribe(updatedTodos => {
        const updatedTodo = updatedTodos.find(t => t.id === todoId);
        expect(updatedTodo?.title).toBe('Updated Title');
        expect(updatedTodo?.completed).toBe(true);
      });
    });
  });

  it('should delete todo correctly', () => {
    // Arrange
    service.addTodo({ title: 'To Delete' });
    
    service.getTodos().subscribe(todos => {
      const todoId = todos[0].id;
      expect(todos.length).toBe(1);
      
      // Act
      service.deleteTodo(todoId);
      
      // Assert
      service.getTodos().subscribe(remainingTodos => {
        expect(remainingTodos.length).toBe(0);
      });
    });
  });

  it('should calculate stats correctly', () => {
    // Arrange
    service.addTodo({ title: 'Active Todo' });
    service.addTodo({ title: 'Completed Todo' });
    
    service.getTodos().subscribe(todos => {
      service.updateTodo(todos[1].id, { completed: true });
      
      // Act & Assert
      service.getStats().subscribe(stats => {
        expect(stats.total).toBe(2);
        expect(stats.active).toBe(1);
        expect(stats.completed).toBe(1);
      });
    });
  });

  it('should handle errors gracefully', () => {
    // Test error handling
    spyOn(console, 'error');
    
    // Simulate localStorage error
    spyOn(Storage.prototype, 'setItem').and.throwError('Storage full');
    
    expect(() => {
      service.addTodo({ title: 'Test' });
    }).not.toThrow();
    
    expect(console.error).toHaveBeenCalled();
  });
});
```

### Testing HTTP Services

```typescript
// api.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { HttpClientTestingModule, HttpTestingController } from '@angular/common/http/testing';
import { ApiService } from './api.service';

describe('ApiService', () => {
  let service: ApiService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [HttpClientTestingModule],
      providers: [ApiService]
    });
    
    service = TestBed.inject(ApiService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify();
  });

  it('should fetch posts', () => {
    // Arrange
    const mockPosts = [
      { id: 1, title: 'Post 1', body: 'Content 1', userId: 1 },
      { id: 2, title: 'Post 2', body: 'Content 2', userId: 1 }
    ];

    // Act
    service.getPosts().subscribe(posts => {
      // Assert
      expect(posts).toEqual(mockPosts);
    });

    // Assert HTTP request
    const req = httpMock.expectOne('https://jsonplaceholder.typicode.com/posts');
    expect(req.request.method).toBe('GET');
    req.flush(mockPosts);
  });

  it('should create post', () => {
    // Arrange
    const newPost = { title: 'New Post', body: 'New Content', userId: 1 };
    const createdPost = { id: 3, ...newPost };

    // Act
    service.addPost(newPost).subscribe(post => {
      // Assert
      expect(post).toEqual(createdPost);
    });

    // Assert HTTP request
    const req = httpMock.expectOne('https://jsonplaceholder.typicode.com/posts');
    expect(req.request.method).toBe('POST');
    expect(req.request.body).toEqual(newPost);
    req.flush(createdPost);
  });

  it('should handle HTTP errors', () => {
    // Act
    service.getPosts().subscribe({
      next: () => fail('Should have failed'),
      error: (error) => {
        // Assert
        expect(error.status).toBe(500);
      }
    });

    // Simulate error
    const req = httpMock.expectOne('https://jsonplaceholder.typicode.com/posts');
    req.flush('Server error', { status: 500, statusText: 'Internal Server Error' });
  });
});
```

## 5. Testing Pipes

```typescript
// filter.pipe.spec.ts
import { FilterPipe } from './filter.pipe';

describe('FilterPipe', () => {
  let pipe: FilterPipe;

  beforeEach(() => {
    pipe = new FilterPipe();
  });

  it('should create an instance', () => {
    expect(pipe).toBeTruthy();
  });

  it('should filter array by search term', () => {
    // Arrange
    const items = [
      { name: 'Apple', category: 'fruit' },
      { name: 'Banana', category: 'fruit' },
      { name: 'Carrot', category: 'vegetable' }
    ];

    // Act
    const result = pipe.transform(items, 'app', 'name');

    // Assert
    expect(result.length).toBe(1);
    expect(result[0].name).toBe('Apple');
  });

  it('should return all items when no search term', () => {
    // Arrange
    const items = [{ name: 'Test' }];

    // Act
    const result = pipe.transform(items, '', 'name');

    // Assert
    expect(result).toEqual(items);
  });

  it('should handle null/undefined input', () => {
    // Act & Assert
    expect(pipe.transform(null, 'test', 'name')).toEqual([]);
    expect(pipe.transform(undefined, 'test', 'name')).toEqual([]);
  });
});
```

## 6. Integration Testing

### Testing Component Communication

```typescript
// parent-child.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { By } from '@angular/platform-browser';
import { ParentComponent } from './parent.component';
import { ChildComponent } from './child.component';

describe('Parent-Child Communication', () => {
  let parentFixture: ComponentFixture<ParentComponent>;
  let parentComponent: ParentComponent;

  beforeEach(async () => {
    await TestBed.configureTestingModule({
      declarations: [ParentComponent, ChildComponent]
    }).compileComponents();

    parentFixture = TestBed.createComponent(ParentComponent);
    parentComponent = parentFixture.componentInstance;
  });

  it('should pass data from parent to child', () => {
    // Arrange
    parentComponent.parentData = 'Hello from parent';
    parentFixture.detectChanges();

    // Act
    const childComponent = parentFixture.debugElement
      .query(By.directive(ChildComponent)).componentInstance;

    // Assert
    expect(childComponent.data).toBe('Hello from parent');
  });

  it('should handle child events in parent', () => {
    // Arrange
    spyOn(parentComponent, 'onChildEvent');
    const childDebugElement = parentFixture.debugElement
      .query(By.directive(ChildComponent));
    const childComponent = childDebugElement.componentInstance;

    // Act
    childComponent.eventEmitter.emit('child data');

    // Assert
    expect(parentComponent.onChildEvent).toHaveBeenCalledWith('child data');
  });
});
```

## 7. End-to-End (E2E) Testing with Cypress

### Installing Cypress

```bash
# Install Cypress
npm install --save-dev cypress

# Open Cypress
npx cypress open
```

### Basic E2E Test

```typescript
// cypress/e2e/todo-app.cy.ts
describe('Todo Application', () => {
  beforeEach(() => {
    cy.visit('/');
    // Clear localStorage
    cy.clearLocalStorage();
  });

  it('should display the app title', () => {
    cy.contains('Todo Management App');
    cy.get('[data-cy="app-title"]').should('be.visible');
  });

  it('should add a new todo', () => {
    // Add new todo
    cy.get('[data-cy="todo-input"]').type('New Test Todo');
    cy.get('[data-cy="add-todo-btn"]').click();

    // Verify todo appears in list
    cy.get('[data-cy="todo-list"]').should('contain', 'New Test Todo');
    cy.get('[data-cy="todo-item"]').should('have.length', 1);
  });

  it('should mark todo as complete', () => {
    // Add todo first
    cy.get('[data-cy="todo-input"]').type('Complete me');
    cy.get('[data-cy="add-todo-btn"]').click();

    // Mark as complete
    cy.get('[data-cy="todo-checkbox"]').first().click();

    // Verify completion
    cy.get('[data-cy="todo-item"]').first()
      .should('have.class', 'completed');
  });

  it('should filter todos', () => {
    // Add multiple todos
    cy.get('[data-cy="todo-input"]').type('Active Todo');
    cy.get('[data-cy="add-todo-btn"]').click();
    
    cy.get('[data-cy="todo-input"]').type('Completed Todo');
    cy.get('[data-cy="add-todo-btn"]').click();
    cy.get('[data-cy="todo-checkbox"]').last().click();

    // Test filter
    cy.get('[data-cy="filter-active"]').click();
    cy.get('[data-cy="todo-item"]').should('have.length', 1);
    cy.get('[data-cy="todo-item"]').should('contain', 'Active Todo');

    cy.get('[data-cy="filter-completed"]').click();
    cy.get('[data-cy="todo-item"]').should('have.length', 1);
    cy.get('[data-cy="todo-item"]').should('contain', 'Completed Todo');
  });

  it('should persist todos after page reload', () => {
    // Add todo
    cy.get('[data-cy="todo-input"]').type('Persistent Todo');
    cy.get('[data-cy="add-todo-btn"]').click();

    // Reload page
    cy.reload();

    // Verify todo is still there
    cy.get('[data-cy="todo-list"]').should('contain', 'Persistent Todo');
  });

  it('should handle error states gracefully', () => {
    // Test error handling by intercepting API calls
    cy.intercept('POST', '/api/todos', { forceNetworkError: true });
    
    cy.get('[data-cy="todo-input"]').type('Error Todo');
    cy.get('[data-cy="add-todo-btn"]').click();

    // Verify error message appears
    cy.get('[data-cy="error-message"]').should('be.visible');
  });
});
```

### Custom Commands

```typescript
// cypress/support/commands.ts
declare global {
  namespace Cypress {
    interface Chainable {
      addTodo(title: string): Chainable<Element>;
      completeTodo(index: number): Chainable<Element>;
      getTodoCount(): Chainable<number>;
    }
  }
}

Cypress.Commands.add('addTodo', (title: string) => {
  cy.get('[data-cy="todo-input"]').type(title);
  cy.get('[data-cy="add-todo-btn"]').click();
});

Cypress.Commands.add('completeTodo', (index: number) => {
  cy.get('[data-cy="todo-checkbox"]').eq(index).click();
});

Cypress.Commands.add('getTodoCount', () => {
  return cy.get('[data-cy="todo-item"]').its('length');
});
```

## 8. Testing Best Practices

### 1. Test Structure (AAA Pattern)
```typescript
it('should do something', () => {
  // Arrange - Set up test data and conditions
  const input = 'test data';
  component.property = input;

  // Act - Execute the code under test
  const result = component.method();

  // Assert - Verify the results
  expect(result).toBe('expected output');
});
```

### 2. Use Data Attributes for E2E Testing
```html
<!-- Use data-cy attributes for stable selectors -->
<button data-cy="add-todo-btn" (click)="addTodo()">Add Todo</button>
<div data-cy="todo-list">
  <div *ngFor="let todo of todos" data-cy="todo-item">
    {{ todo.title }}
  </div>
</div>
```

### 3. Mock External Dependencies
```typescript
// Don't test external libraries, mock them
const mockRouter = jasmine.createSpyObj('Router', ['navigate']);

TestBed.configureTestingModule({
  providers: [
    { provide: Router, useValue: mockRouter }
  ]
});
```

### 4. Test Edge Cases
```typescript
it('should handle empty input', () => {
  expect(service.processInput('')).toBe('');
});

it('should handle null input', () => {
  expect(service.processInput(null)).toBe('');
});

it('should handle very long input', () => {
  const longInput = 'a'.repeat(10000);
  expect(() => service.processInput(longInput)).not.toThrow();
});
```

### 5. Use Page Objects for E2E Tests
```typescript
// cypress/support/pages/todo-page.ts
export class TodoPage {
  visit() {
    cy.visit('/todos');
  }

  addTodo(title: string) {
    cy.get('[data-cy="todo-input"]').type(title);
    cy.get('[data-cy="add-todo-btn"]').click();
    return this;
  }

  getTodoCount() {
    return cy.get('[data-cy="todo-item"]');
  }

  filterByStatus(status: 'all' | 'active' | 'completed') {
    cy.get(`[data-cy="filter-${status}"]`).click();
    return this;
  }
}
```

## 9. Running Tests

### Unit Tests
```bash
# Run tests once
ng test --watch=false

# Run tests with coverage
ng test --code-coverage --watch=false

# Run tests in headless mode
ng test --browsers ChromeHeadless --watch=false

# Run specific test file
ng test --include='**/todo.service.spec.ts'
```

### E2E Tests
```bash
# Open Cypress GUI
npx cypress open

# Run Cypress tests headlessly
npx cypress run

# Run specific spec
npx cypress run --spec "cypress/e2e/todo-app.cy.ts"
```

## 10. Test Coverage and Reporting

### Coverage Configuration
```javascript
// karma.conf.js
module.exports = function (config) {
  config.set({
    // ... other config
    coverageReporter: {
      dir: require('path').join(__dirname, './coverage'),
      subdir: '.',
      reporters: [
        { type: 'html' },
        { type: 'text-summary' },
        { type: 'lcovonly' }
      ]
    },
    thresholds: {
      statements: 80,
      lines: 80,
      branches: 80,
      functions: 80
    }
  });
};
```

## 11. Practice Exercises

### Exercise 1: Test a Calculator Component
Create tests for a calculator component that can add, subtract, multiply, and divide numbers.

### Exercise 2: Test Form Validation
Write tests for a user registration form with email and password validation.

### Exercise 3: Test Async Operations
Create tests for a service that fetches data from an API with loading states and error handling.

### Exercise 4: E2E User Journey
Write an E2E test that covers a complete user journey through your todo application.

## 12. Testing Checklist

### Unit Tests ✅
- [ ] Component creation and basic functionality
- [ ] Component inputs and outputs
- [ ] Event handling and user interactions
- [ ] Service methods and business logic
- [ ] Error handling and edge cases
- [ ] Async operations and observables

### Integration Tests ✅
- [ ] Component communication (parent-child)
- [ ] Service integration with components
- [ ] Routing and navigation
- [ ] Form submissions and validation

### E2E Tests ✅
- [ ] Critical user paths
- [ ] Form submissions
- [ ] Navigation flows
- [ ] Error states
- [ ] Cross-browser compatibility

## Key Takeaways

1. **Test early and often**: Write tests as you develop
2. **Focus on behavior**: Test what the code does, not how it does it
3. **Mock dependencies**: Isolate units under test
4. **Test edge cases**: Handle null, empty, and error conditions
5. **Keep tests simple**: One assertion per test when possible
6. **Use descriptive names**: Tests should read like specifications
7. **Maintain tests**: Update tests when code changes

## What's Next?

With testing skills mastered, you can:
- Build reliable, maintainable applications
- Refactor with confidence
- Implement continuous integration/continuous deployment (CI/CD)
- Explore advanced testing patterns like Test-Driven Development (TDD)

Testing is not optional—it's essential for professional Angular development! 🧪✅
