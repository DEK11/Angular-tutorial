# Lesson 4: Routing and Navigation

## Learning Objectives
By the end of this lesson, you will:
- Understand Angular Router and navigation
- Configure routes for your application
- Navigate between components programmatically
- Use route parameters and query parameters
- Implement route guards for security
- Handle nested routing
- Create a fully navigable multi-page application

## 1. What is Angular Router?

Angular Router enables navigation between different views/components in your single-page application (SPA). It:
- Maps URLs to components
- Manages browser history
- Supports parameters and query strings
- Provides navigation guards for security
- Enables lazy loading for performance

## 2. Basic Router Setup

### Step 1: Configure Routes
When you create an Angular project with `--routing`, you get `app-routing.module.ts`:

```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './components/home/home.component';
import { AboutComponent } from './components/about/about.component';
import { ContactComponent } from './components/contact/contact.component';
import { NotFoundComponent } from './components/not-found/not-found.component';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'contact', component: ContactComponent },
  { path: '**', component: NotFoundComponent } // Wildcard route - must be last
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

### Step 2: Add Router Outlet
In your `app.component.html`, add the router outlet where components will be displayed:

```html
<!-- app.component.html -->
<nav class="navbar">
  <div class="nav-brand">
    <a routerLink="/home">My Angular App</a>
  </div>
  
  <ul class="nav-menu">
    <li><a routerLink="/home" routerLinkActive="active">Home</a></li>
    <li><a routerLink="/about" routerLinkActive="active">About</a></li>
    <li><a routerLink="/contact" routerLinkActive="active">Contact</a></li>
  </ul>
</nav>

<!-- This is where routed components will be displayed -->
<router-outlet></router-outlet>

<footer class="footer">
  <p>&copy; 2024 My Angular App</p>
</footer>
```

### Step 3: Create Components
```bash
ng generate component components/home
ng generate component components/about
ng generate component components/contact
ng generate component components/not-found
```

## 3. Navigation Methods

### Template Navigation
```html
<!-- Using routerLink directive -->
<a routerLink="/home">Home</a>
<a [routerLink]="['/user', userId]">User Profile</a>

<!-- With query parameters -->
<a [routerLink]="['/search']" [queryParams]="{q: 'angular', sort: 'date'}">Search</a>

<!-- With fragment (hash) -->
<a [routerLink]="['/about']" fragment="team">About Team</a>

<!-- Active link styling -->
<a routerLink="/home" routerLinkActive="active-link">Home</a>
```

### Programmatic Navigation
```typescript
// In component
import { Router } from '@angular/router';

constructor(private router: Router) {}

goToHome() {
  this.router.navigate(['/home']);
}

goToUserProfile(userId: number) {
  this.router.navigate(['/user', userId]);
}

goToSearch() {
  this.router.navigate(['/search'], {
    queryParams: { q: 'angular', sort: 'date' },
    fragment: 'results'
  });
}
```

## 4. Route Parameters

### Path Parameters
```typescript
// Route configuration
{ path: 'user/:id', component: UserComponent }
{ path: 'post/:id/:slug', component: PostComponent }

// UserComponent
import { ActivatedRoute } from '@angular/router';

export class UserComponent implements OnInit {
  userId: string | null = null;

  constructor(private route: ActivatedRoute) {}

  ngOnInit() {
    // Get parameter from URL
    this.userId = this.route.snapshot.paramMap.get('id');
    
    // Or subscribe to parameter changes
    this.route.paramMap.subscribe(params => {
      this.userId = params.get('id');
      this.loadUser(this.userId);
    });
  }
}
```

### Query Parameters
```typescript
// URL: /search?q=angular&category=tutorial&page=2
export class SearchComponent implements OnInit {
  searchTerm = '';
  category = '';
  page = 1;

  constructor(private route: ActivatedRoute) {}

  ngOnInit() {
    // Get query parameters
    this.route.queryParams.subscribe(params => {
      this.searchTerm = params['q'] || '';
      this.category = params['category'] || '';
      this.page = +params['page'] || 1;
      this.performSearch();
    });
  }
}
```

## 5. Complete Example: Blog Application

Let's build a complete blog application with routing:

### App Routing Module
```typescript
// app-routing.module.ts
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './components/home/home.component';
import { BlogListComponent } from './components/blog-list/blog-list.component';
import { BlogPostComponent } from './components/blog-post/blog-post.component';
import { CreatePostComponent } from './components/create-post/create-post.component';
import { AboutComponent } from './components/about/about.component';
import { NotFoundComponent } from './components/not-found/not-found.component';

const routes: Routes = [
  { path: '', redirectTo: '/home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent },
  { path: 'blog', component: BlogListComponent },
  { path: 'blog/new', component: CreatePostComponent },
  { path: 'blog/:id', component: BlogPostComponent },
  { path: 'about', component: AboutComponent },
  { path: '**', component: NotFoundComponent }
];

@NgModule({
  imports: [RouterModule.forRoot(routes, {
    enableTracing: false, // Set to true for debugging
    scrollPositionRestoration: 'top' // Scroll to top on route change
  })],
  exports: [RouterModule]
})
export class AppRoutingModule { }
```

### Main App Template
```html
<!-- app.component.html -->
<div class="app">
  <header class="header">
    <nav class="navbar">
      <div class="nav-brand">
        <a routerLink="/home">
          <h1>My Blog</h1>
        </a>
      </div>
      
      <ul class="nav-menu">
        <li>
          <a routerLink="/home" 
             routerLinkActive="active"
             [routerLinkActiveOptions]="{exact: true}">
            Home
          </a>
        </li>
        <li>
          <a routerLink="/blog" 
             routerLinkActive="active">
            Blog
          </a>
        </li>
        <li>
          <a routerLink="/blog/new" 
             routerLinkActive="active">
            Write Post
          </a>
        </li>
        <li>
          <a routerLink="/about" 
             routerLinkActive="active">
            About
          </a>
        </li>
      </ul>
    </nav>
  </header>

  <main class="main-content">
    <router-outlet></router-outlet>
  </main>

  <footer class="footer">
    <p>&copy; 2024 My Blog. Built with Angular.</p>
  </footer>
</div>
```

### Blog List Component
```typescript
// blog-list.component.ts
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-blog-list',
  template: `
    <div class="blog-list">
      <div class="header">
        <h1>Blog Posts</h1>
        <button (click)="createNewPost()" class="btn-primary">
          Create New Post
        </button>
      </div>

      <div class="search-bar">
        <input 
          [(ngModel)]="searchTerm" 
          (input)="filterPosts()"
          placeholder="Search posts..."
          class="search-input">
      </div>

      <div class="posts" *ngIf="filteredPosts.length > 0">
        <div *ngFor="let post of filteredPosts" class="post-card">
          <h3>{{ post.title }}</h3>
          <p class="post-excerpt">{{ post.excerpt }}</p>
          <div class="post-meta">
            <span class="date">{{ post.date | date:'mediumDate' }}</span>
            <span class="author">by {{ post.author }}</span>
          </div>
          <button (click)="viewPost(post.id)" class="btn-read-more">
            Read More
          </button>
        </div>
      </div>

      <div *ngIf="filteredPosts.length === 0" class="no-posts">
        <p>No posts found.</p>
      </div>
    </div>
  `,
  styles: [`
    .blog-list { max-width: 800px; margin: 0 auto; padding: 20px; }
    .header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 30px; }
    .search-bar { margin-bottom: 30px; }
    .search-input { width: 100%; padding: 12px; border: 1px solid #ddd; border-radius: 8px; }
    .post-card { 
      border: 1px solid #eee; 
      border-radius: 8px; 
      padding: 20px; 
      margin-bottom: 20px;
      transition: box-shadow 0.2s;
    }
    .post-card:hover { box-shadow: 0 4px 12px rgba(0,0,0,0.1); }
    .post-excerpt { color: #666; margin: 10px 0; }
    .post-meta { color: #999; font-size: 14px; margin: 15px 0; }
    .btn-primary, .btn-read-more { 
      background: #007bff; 
      color: white; 
      border: none; 
      padding: 10px 20px; 
      border-radius: 6px; 
      cursor: pointer; 
    }
    .btn-primary:hover, .btn-read-more:hover { background: #0056b3; }
    .no-posts { text-align: center; color: #666; padding: 40px; }
  `]
})
export class BlogListComponent implements OnInit {
  posts = [
    {
      id: 1,
      title: 'Getting Started with Angular',
      excerpt: 'Learn the basics of Angular framework and build your first application.',
      content: 'Full content here...',
      author: 'John Doe',
      date: new Date('2024-01-15')
    },
    {
      id: 2,
      title: 'Angular Routing Explained',
      excerpt: 'Master navigation and routing in Angular applications.',
      content: 'Full content here...',
      author: 'Jane Smith',
      date: new Date('2024-01-20')
    },
    {
      id: 3,
      title: 'Services and Dependency Injection',
      excerpt: 'Understanding how to create and use services in Angular.',
      content: 'Full content here...',
      author: 'Bob Johnson',
      date: new Date('2024-01-25')
    }
  ];

  filteredPosts = [...this.posts];
  searchTerm = '';

  constructor(private router: Router) {}

  ngOnInit() {}

  filterPosts() {
    this.filteredPosts = this.posts.filter(post =>
      post.title.toLowerCase().includes(this.searchTerm.toLowerCase()) ||
      post.excerpt.toLowerCase().includes(this.searchTerm.toLowerCase())
    );
  }

  viewPost(postId: number) {
    this.router.navigate(['/blog', postId]);
  }

  createNewPost() {
    this.router.navigate(['/blog/new']);
  }
}
```

### Blog Post Component
```typescript
// blog-post.component.ts
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute, Router } from '@angular/router';
import { Location } from '@angular/common';

@Component({
  selector: 'app-blog-post',
  template: `
    <article class="blog-post" *ngIf="post">
      <header class="post-header">
        <button (click)="goBack()" class="back-btn">← Back to Blog</button>
        <h1>{{ post.title }}</h1>
        <div class="post-meta">
          <span class="date">{{ post.date | date:'fullDate' }}</span>
          <span class="author">by {{ post.author }}</span>
        </div>
      </header>

      <div class="post-content">
        <p>{{ post.content }}</p>
      </div>

      <footer class="post-footer">
        <div class="navigation">
          <button 
            *ngIf="previousPost" 
            (click)="navigateToPost(previousPost.id)"
            class="nav-btn">
            ← {{ previousPost.title }}
          </button>
          
          <button 
            *ngIf="nextPost" 
            (click)="navigateToPost(nextPost.id)"
            class="nav-btn">
            {{ nextPost.title }} →
          </button>
        </div>
      </footer>
    </article>

    <div *ngIf="!post" class="post-not-found">
      <h2>Post Not Found</h2>
      <p>The blog post you're looking for doesn't exist.</p>
      <button (click)="goToBlog()" class="btn-primary">View All Posts</button>
    </div>
  `,
  styles: [`
    .blog-post { max-width: 800px; margin: 0 auto; padding: 20px; }
    .back-btn { 
      background: none; 
      border: 1px solid #ddd; 
      padding: 8px 16px; 
      border-radius: 6px; 
      cursor: pointer;
      margin-bottom: 20px;
    }
    .post-header h1 { color: #333; margin: 20px 0; }
    .post-meta { color: #666; margin-bottom: 30px; }
    .post-content { line-height: 1.8; font-size: 16px; margin: 30px 0; }
    .post-footer { border-top: 1px solid #eee; padding-top: 20px; margin-top: 40px; }
    .navigation { display: flex; justify-content: space-between; gap: 10px; }
    .nav-btn { 
      background: #f8f9fa; 
      border: 1px solid #ddd; 
      padding: 10px 15px; 
      border-radius: 6px; 
      cursor: pointer;
      flex: 1;
      text-align: center;
    }
    .nav-btn:hover { background: #e9ecef; }
    .post-not-found { text-align: center; padding: 60px 20px; }
    .btn-primary { 
      background: #007bff; 
      color: white; 
      border: none; 
      padding: 12px 24px; 
      border-radius: 6px; 
      cursor: pointer; 
    }
  `]
})
export class BlogPostComponent implements OnInit {
  post: any = null;
  previousPost: any = null;
  nextPost: any = null;

  private posts = [
    {
      id: 1,
      title: 'Getting Started with Angular',
      content: 'Angular is a powerful framework for building web applications. In this comprehensive guide, we\'ll explore the fundamentals of Angular development, from setting up your first project to building complex, scalable applications. Angular provides a robust platform with features like two-way data binding, dependency injection, and a modular architecture that makes it perfect for both small projects and enterprise applications.',
      author: 'John Doe',
      date: new Date('2024-01-15')
    },
    {
      id: 2,
      title: 'Angular Routing Explained',
      content: 'Navigation is a crucial part of any web application. Angular\'s Router provides powerful tools for managing navigation between different views in your application. In this post, we\'ll dive deep into configuring routes, handling parameters, implementing guards, and creating a seamless navigation experience for your users. We\'ll also explore advanced features like lazy loading and nested routing.',
      author: 'Jane Smith',
      date: new Date('2024-01-20')
    },
    {
      id: 3,
      title: 'Services and Dependency Injection',
      content: 'Services are the backbone of Angular applications, providing a way to share data and functionality across components. Angular\'s dependency injection system makes it easy to manage services and their dependencies. In this detailed guide, we\'ll learn how to create services, understand dependency injection, make HTTP requests, and manage application state effectively.',
      author: 'Bob Johnson',
      date: new Date('2024-01-25')
    }
  ];

  constructor(
    private route: ActivatedRoute,
    private router: Router,
    private location: Location
  ) {}

  ngOnInit() {
    this.route.paramMap.subscribe(params => {
      const id = Number(params.get('id'));
      this.loadPost(id);
    });
  }

  loadPost(id: number) {
    this.post = this.posts.find(p => p.id === id);
    
    if (this.post) {
      const currentIndex = this.posts.findIndex(p => p.id === id);
      this.previousPost = currentIndex > 0 ? this.posts[currentIndex - 1] : null;
      this.nextPost = currentIndex < this.posts.length - 1 ? this.posts[currentIndex + 1] : null;
    }
  }

  navigateToPost(id: number) {
    this.router.navigate(['/blog', id]);
  }

  goBack() {
    this.location.back();
  }

  goToBlog() {
    this.router.navigate(['/blog']);
  }
}
```

## 6. Route Guards

Route guards protect routes based on certain conditions:

```typescript
// auth.guard.ts
import { Injectable } from '@angular/core';
import { CanActivate, Router } from '@angular/router';
import { AuthService } from './auth.service';

@Injectable({
  providedIn: 'root'
})
export class AuthGuard implements CanActivate {
  constructor(private authService: AuthService, private router: Router) {}

  canActivate(): boolean {
    if (this.authService.isLoggedIn()) {
      return true;
    } else {
      this.router.navigate(['/login']);
      return false;
    }
  }
}

// Use in routing
{
  path: 'admin',
  component: AdminComponent,
  canActivate: [AuthGuard]
}
```

## 7. Styling and CSS

Add these styles to make your navigation look professional:

```css
/* app.component.css */
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

.header {
  background: #fff;
  border-bottom: 1px solid #e0e0e0;
  position: sticky;
  top: 0;
  z-index: 100;
}

.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
  height: 60px;
}

.nav-brand a {
  text-decoration: none;
  color: #333;
}

.nav-brand h1 {
  margin: 0;
  font-size: 24px;
  color: #007bff;
}

.nav-menu {
  display: flex;
  list-style: none;
  margin: 0;
  padding: 0;
  gap: 30px;
}

.nav-menu a {
  text-decoration: none;
  color: #666;
  font-weight: 500;
  padding: 8px 16px;
  border-radius: 6px;
  transition: all 0.2s;
}

.nav-menu a:hover {
  color: #007bff;
  background: #f8f9fa;
}

.nav-menu a.active {
  color: #007bff;
  background: #e3f2fd;
}

.main-content {
  flex: 1;
  background: #f8f9fa;
  padding: 40px 0;
}

.footer {
  background: #333;
  color: white;
  text-align: center;
  padding: 20px;
}
```

## 8. Best Practices

1. **Route Order**: Most specific routes first, wildcard route last
2. **Lazy Loading**: Use for large feature modules
3. **Route Guards**: Protect sensitive routes
4. **SEO-Friendly**: Use proper titles and meta tags
5. **Error Handling**: Always have a 404 page
6. **Navigation**: Provide clear navigation cues

## 9. Practice Exercises

### Exercise 1: Add User Authentication
Create login/logout functionality with route guards.

### Exercise 2: Nested Routes
Implement nested routing for user profiles with sub-sections.

### Exercise 3: Query Parameters
Add pagination and filtering using query parameters.

## 10. Key Takeaways

1. **Router configures navigation**: Maps URLs to components
2. **Multiple navigation methods**: Template and programmatic
3. **Parameter handling**: Path and query parameters
4. **Route guards**: Protect routes with security logic
5. **User experience**: Smooth navigation enhances UX

## What's Next?

In the Final Project lesson, we'll build a complete Todo application that combines everything you've learned:
- Components and data binding
- Services and HTTP requests
- Routing and navigation
- Modern UI design

Congratulations on mastering Angular routing! 🎉
