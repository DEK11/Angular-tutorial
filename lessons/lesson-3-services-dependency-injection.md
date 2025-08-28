# Lesson 3: Services and Dependency Injection

## Learning Objectives
By the end of this lesson, you will:
- Understand what Angular services are and why they're important
- Create and use Angular services
- Understand dependency injection (DI)
- Make HTTP requests using Angular's HttpClient
- Work with Observables for async data
- Share data between components using services

## 1. What are Services?

Services in Angular are classes that:
- Handle business logic
- Manage data and state
- Communicate with APIs
- Provide shared functionality across components

Services follow the **Single Responsibility Principle** - each service should have one clear purpose.

## 2. Creating Your First Service

### Generate a Service
```bash
ng generate service services/user
# or
ng g s services/user
```

This creates:
- `user.service.ts` - The service class
- `user.service.spec.ts` - Unit tests

### Basic Service Structure
```typescript
// user.service.ts
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class UserService {
  private users = [
    { id: 1, name: 'John Doe', email: 'john@example.com' },
    { id: 2, name: 'Jane Smith', email: 'jane@example.com' }
  ];

  constructor() { }

  getAllUsers() {
    return this.users;
  }

  getUserById(id: number) {
    return this.users.find(user => user.id === id);
  }

  addUser(user: any) {
    const newUser = {
      id: this.users.length + 1,
      ...user
    };
    this.users.push(newUser);
    return newUser;
  }

  updateUser(id: number, updatedUser: any) {
    const index = this.users.findIndex(user => user.id === id);
    if (index !== -1) {
      this.users[index] = { ...this.users[index], ...updatedUser };
      return this.users[index];
    }
    return null;
  }

  deleteUser(id: number) {
    const index = this.users.findIndex(user => user.id === id);
    if (index !== -1) {
      return this.users.splice(index, 1)[0];
    }
    return null;
  }
}
```

## 3. Using Services in Components

### Dependency Injection in Action
```typescript
// app.component.ts
import { Component, OnInit } from '@angular/core';
import { UserService } from './services/user.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  users: any[] = [];
  selectedUser: any = null;
  newUser = { name: '', email: '' };

  constructor(private userService: UserService) {
    // Service is automatically injected
  }

  ngOnInit() {
    this.loadUsers();
  }

  loadUsers() {
    this.users = this.userService.getAllUsers();
  }

  addUser() {
    if (this.newUser.name && this.newUser.email) {
      this.userService.addUser(this.newUser);
      this.newUser = { name: '', email: '' };
      this.loadUsers();
    }
  }

  selectUser(user: any) {
    this.selectedUser = { ...user };
  }

  updateUser() {
    if (this.selectedUser) {
      this.userService.updateUser(this.selectedUser.id, this.selectedUser);
      this.selectedUser = null;
      this.loadUsers();
    }
  }

  deleteUser(id: number) {
    this.userService.deleteUser(id);
    this.loadUsers();
  }
}
```

## 4. HTTP Client Service

For real-world applications, you'll often need to communicate with APIs:

### Setup HttpClientModule
```typescript
// app.module.ts
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';
import { HttpClientModule } from '@angular/common/http';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [AppComponent],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule,
    HttpClientModule  // Add this
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

### HTTP Service Example
```typescript
// api.service.ts
import { Injectable } from '@angular/core';
import { HttpClient, HttpHeaders } from '@angular/common/http';
import { Observable, of } from 'rxjs';
import { catchError, map } from 'rxjs/operators';

export interface Post {
  id: number;
  title: string;
  body: string;
  userId: number;
}

@Injectable({
  providedIn: 'root'
})
export class ApiService {
  private apiUrl = 'https://jsonplaceholder.typicode.com/posts';

  constructor(private http: HttpClient) { }

  // GET all posts
  getPosts(): Observable<Post[]> {
    return this.http.get<Post[]>(this.apiUrl)
      .pipe(
        catchError(this.handleError<Post[]>('getPosts', []))
      );
  }

  // GET post by id
  getPost(id: number): Observable<Post> {
    const url = `${this.apiUrl}/${id}`;
    return this.http.get<Post>(url)
      .pipe(
        catchError(this.handleError<Post>(`getPost id=${id}`))
      );
  }

  // POST new post
  addPost(post: Post): Observable<Post> {
    return this.http.post<Post>(this.apiUrl, post)
      .pipe(
        catchError(this.handleError<Post>('addPost'))
      );
  }

  // PUT update post
  updatePost(post: Post): Observable<any> {
    const url = `${this.apiUrl}/${post.id}`;
    return this.http.put(url, post)
      .pipe(
        catchError(this.handleError<any>('updatePost'))
      );
  }

  // DELETE post
  deletePost(id: number): Observable<Post> {
    const url = `${this.apiUrl}/${id}`;
    return this.http.delete<Post>(url)
      .pipe(
        catchError(this.handleError<Post>('deletePost'))
      );
  }

  // Error handling
  private handleError<T>(operation = 'operation', result?: T) {
    return (error: any): Observable<T> => {
      console.error(`${operation} failed: ${error.message}`);
      return of(result as T);
    };
  }
}
```

## 5. Working with Observables

### Component Using HTTP Service
```typescript
// posts.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { ApiService, Post } from './api.service';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-posts',
  template: `
    <div class="posts-container">
      <h2>Blog Posts</h2>
      
      <div class="loading" *ngIf="loading">Loading posts...</div>
      
      <div class="error" *ngIf="error">{{ error }}</div>
      
      <!-- Add new post form -->
      <div class="add-post">
        <h3>Add New Post</h3>
        <input [(ngModel)]="newPost.title" placeholder="Post title">
        <textarea [(ngModel)]="newPost.body" placeholder="Post content"></textarea>
        <button (click)="addPost()" [disabled]="!newPost.title || !newPost.body">
          Add Post
        </button>
      </div>
      
      <!-- Posts list -->
      <div class="posts-list">
        <div *ngFor="let post of posts" class="post-card">
          <h4>{{ post.title }}</h4>
          <p>{{ post.body }}</p>
          <div class="post-actions">
            <button (click)="editPost(post)" class="btn-edit">Edit</button>
            <button (click)="deletePost(post.id)" class="btn-delete">Delete</button>
          </div>
        </div>
      </div>
      
      <!-- Edit modal -->
      <div *ngIf="editingPost" class="modal">
        <div class="modal-content">
          <h3>Edit Post</h3>
          <input [(ngModel)]="editingPost.title" placeholder="Post title">
          <textarea [(ngModel)]="editingPost.body" placeholder="Post content"></textarea>
          <div class="modal-actions">
            <button (click)="savePost()">Save</button>
            <button (click)="cancelEdit()">Cancel</button>
          </div>
        </div>
      </div>
    </div>
  `,
  styles: [`
    .posts-container { max-width: 800px; margin: 0 auto; padding: 20px; }
    .post-card { 
      border: 1px solid #ddd; 
      padding: 15px; 
      margin: 10px 0; 
      border-radius: 8px;
    }
    .add-post { 
      background: #f5f5f5; 
      padding: 20px; 
      border-radius: 8px; 
      margin-bottom: 20px; 
    }
    .add-post input, .add-post textarea { 
      width: 100%; 
      margin: 5px 0; 
      padding: 10px; 
    }
    .modal { 
      position: fixed; 
      top: 0; left: 0; 
      width: 100%; height: 100%; 
      background: rgba(0,0,0,0.5); 
      display: flex; 
      justify-content: center; 
      align-items: center; 
    }
    .modal-content { 
      background: white; 
      padding: 20px; 
      border-radius: 8px; 
      width: 500px; 
    }
    .btn-edit { background: #007bff; color: white; }
    .btn-delete { background: #dc3545; color: white; }
    button { padding: 8px 15px; margin: 5px; border: none; border-radius: 4px; cursor: pointer; }
  `]
})
export class PostsComponent implements OnInit, OnDestroy {
  posts: Post[] = [];
  newPost: Partial<Post> = { title: '', body: '', userId: 1 };
  editingPost: Post | null = null;
  loading = false;
  error = '';
  
  private subscriptions: Subscription[] = [];

  constructor(private apiService: ApiService) { }

  ngOnInit() {
    this.loadPosts();
  }

  ngOnDestroy() {
    this.subscriptions.forEach(sub => sub.unsubscribe());
  }

  loadPosts() {
    this.loading = true;
    this.error = '';
    
    const sub = this.apiService.getPosts().subscribe({
      next: (posts) => {
        this.posts = posts.slice(0, 10); // Show first 10 posts
        this.loading = false;
      },
      error: (error) => {
        this.error = 'Failed to load posts';
        this.loading = false;
        console.error('Error loading posts:', error);
      }
    });
    
    this.subscriptions.push(sub);
  }

  addPost() {
    if (!this.newPost.title || !this.newPost.body) return;
    
    const sub = this.apiService.addPost(this.newPost as Post).subscribe({
      next: (post) => {
        this.posts.unshift(post); // Add to beginning of list
        this.newPost = { title: '', body: '', userId: 1 };
      },
      error: (error) => {
        this.error = 'Failed to add post';
        console.error('Error adding post:', error);
      }
    });
    
    this.subscriptions.push(sub);
  }

  editPost(post: Post) {
    this.editingPost = { ...post };
  }

  savePost() {
    if (!this.editingPost) return;
    
    const sub = this.apiService.updatePost(this.editingPost).subscribe({
      next: () => {
        const index = this.posts.findIndex(p => p.id === this.editingPost!.id);
        if (index !== -1) {
          this.posts[index] = { ...this.editingPost! };
        }
        this.editingPost = null;
      },
      error: (error) => {
        this.error = 'Failed to update post';
        console.error('Error updating post:', error);
      }
    });
    
    this.subscriptions.push(sub);
  }

  cancelEdit() {
    this.editingPost = null;
  }

  deletePost(id: number) {
    if (!confirm('Are you sure you want to delete this post?')) return;
    
    const sub = this.apiService.deletePost(id).subscribe({
      next: () => {
        this.posts = this.posts.filter(p => p.id !== id);
      },
      error: (error) => {
        this.error = 'Failed to delete post';
        console.error('Error deleting post:', error);
      }
    });
    
    this.subscriptions.push(sub);
  }
}
```

## 6. State Management Service

For sharing data between components:

```typescript
// state.service.ts
import { Injectable } from '@angular/core';
import { BehaviorSubject, Observable } from 'rxjs';

export interface AppState {
  currentUser: any;
  theme: 'light' | 'dark';
  notifications: any[];
}

@Injectable({
  providedIn: 'root'
})
export class StateService {
  private initialState: AppState = {
    currentUser: null,
    theme: 'light',
    notifications: []
  };

  private stateSubject = new BehaviorSubject<AppState>(this.initialState);
  public state$ = this.stateSubject.asObservable();

  constructor() {
    // Load state from localStorage on initialization
    this.loadState();
  }

  // Get current state snapshot
  getCurrentState(): AppState {
    return this.stateSubject.value;
  }

  // Update entire state
  updateState(newState: Partial<AppState>) {
    const currentState = this.getCurrentState();
    const updatedState = { ...currentState, ...newState };
    this.stateSubject.next(updatedState);
    this.saveState(updatedState);
  }

  // Specific state updates
  setCurrentUser(user: any) {
    this.updateState({ currentUser: user });
  }

  setTheme(theme: 'light' | 'dark') {
    this.updateState({ theme });
  }

  addNotification(notification: any) {
    const currentNotifications = this.getCurrentState().notifications;
    const newNotification = {
      id: Date.now(),
      timestamp: new Date(),
      ...notification
    };
    this.updateState({ 
      notifications: [...currentNotifications, newNotification] 
    });
  }

  removeNotification(id: number) {
    const currentNotifications = this.getCurrentState().notifications;
    this.updateState({ 
      notifications: currentNotifications.filter(n => n.id !== id) 
    });
  }

  // Persistence
  private saveState(state: AppState) {
    localStorage.setItem('app-state', JSON.stringify(state));
  }

  private loadState() {
    const saved = localStorage.getItem('app-state');
    if (saved) {
      try {
        const state = JSON.parse(saved);
        this.stateSubject.next({ ...this.initialState, ...state });
      } catch (error) {
        console.error('Error loading saved state:', error);
      }
    }
  }

  clearState() {
    this.stateSubject.next(this.initialState);
    localStorage.removeItem('app-state');
  }
}
```

## 7. Using State Service in Components

```typescript
// header.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { StateService } from './state.service';
import { Subscription } from 'rxjs';

@Component({
  selector: 'app-header',
  template: `
    <header [class.dark-theme]="isDarkTheme">
      <h1>My App</h1>
      
      <div class="user-info" *ngIf="currentUser">
        Welcome, {{ currentUser.name }}!
      </div>
      
      <div class="controls">
        <button (click)="toggleTheme()">
          {{ isDarkTheme ? 'Light' : 'Dark' }} Theme
        </button>
        
        <div class="notifications">
          <button (click)="showNotifications = !showNotifications">
            Notifications ({{ notifications.length }})
          </button>
          
          <div *ngIf="showNotifications" class="notification-panel">
            <div *ngFor="let notification of notifications" class="notification">
              {{ notification.message }}
              <button (click)="removeNotification(notification.id)">×</button>
            </div>
          </div>
        </div>
      </div>
    </header>
  `
})
export class HeaderComponent implements OnInit, OnDestroy {
  currentUser: any = null;
  isDarkTheme = false;
  notifications: any[] = [];
  showNotifications = false;
  
  private subscription: Subscription = new Subscription();

  constructor(private stateService: StateService) {}

  ngOnInit() {
    this.subscription.add(
      this.stateService.state$.subscribe(state => {
        this.currentUser = state.currentUser;
        this.isDarkTheme = state.theme === 'dark';
        this.notifications = state.notifications;
      })
    );
  }

  ngOnDestroy() {
    this.subscription.unsubscribe();
  }

  toggleTheme() {
    const newTheme = this.isDarkTheme ? 'light' : 'dark';
    this.stateService.setTheme(newTheme);
  }

  removeNotification(id: number) {
    this.stateService.removeNotification(id);
  }
}
```

## 8. Best Practices

1. **Use the @Injectable decorator**: Always use `@Injectable({ providedIn: 'root' })`
2. **Single responsibility**: One service, one purpose
3. **Handle errors**: Always implement proper error handling
4. **Unsubscribe**: Prevent memory leaks by unsubscribing from Observables
5. **Use interfaces**: Define TypeScript interfaces for your data
6. **Separate concerns**: Keep business logic in services, not components

## 9. Practice Exercises

### Exercise 1: Weather Service
Create a service that fetches weather data:
```typescript
@Injectable({ providedIn: 'root' })
export class WeatherService {
  private apiKey = 'your-api-key';
  private apiUrl = 'https://api.openweathermap.org/data/2.5';

  getWeather(city: string): Observable<any> {
    const url = `${this.apiUrl}/weather?q=${city}&appid=${this.apiKey}&units=metric`;
    return this.http.get(url);
  }
}
```

### Exercise 2: Shopping Cart Service
Create a service to manage a shopping cart:
```typescript
@Injectable({ providedIn: 'root' })
export class CartService {
  private items: any[] = [];
  private itemsSubject = new BehaviorSubject<any[]>([]);
  public items$ = this.itemsSubject.asObservable();

  addToCart(item: any) {
    this.items.push(item);
    this.itemsSubject.next([...this.items]);
  }

  removeFromCart(itemId: number) {
    this.items = this.items.filter(item => item.id !== itemId);
    this.itemsSubject.next([...this.items]);
  }

  getTotal(): number {
    return this.items.reduce((total, item) => total + item.price, 0);
  }
}
```

## 10. Key Takeaways

1. **Services centralize logic**: Move business logic out of components
2. **Dependency injection**: Angular automatically provides service instances
3. **HTTP Client**: Use for API communication with proper error handling
4. **Observables**: Handle asynchronous data streams
5. **State management**: Services can manage shared application state
6. **Memory management**: Always unsubscribe from Observables

## What's Next?

In Lesson 4, we'll explore:
- Angular Router for navigation
- Route parameters and guards
- Lazy loading modules
- Navigation strategies

Excellent work mastering services and dependency injection! 🎯
