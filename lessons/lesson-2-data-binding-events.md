# Lesson 2: Data Binding and Event Handling

## Learning Objectives
By the end of this lesson, you will:
- Understand the four types of data binding in Angular
- Handle user events and interactions
- Create interactive components
- Use template reference variables
- Implement two-way data binding

## 1. Types of Data Binding

Angular provides four types of data binding:

### 1. Interpolation (Component → Template)
Display component properties in the template:
```html
<p>{{ message }}</p>
<h1>{{ title.toUpperCase() }}</h1>
<p>2 + 2 = {{ 2 + 2 }}</p>
```

### 2. Property Binding (Component → Template)
Bind component properties to element properties:
```html
<!-- Binding to element properties -->
<img [src]="imageUrl" [alt]="imageDescription">
<button [disabled]="isDisabled">Click me</button>

<!-- Binding to custom component properties -->
<app-child [data]="parentData"></app-child>
```

### 3. Event Binding (Template → Component)
Handle events from the template:
```html
<button (click)="onClick()">Click me</button>
<input (keyup)="onKeyUp($event)">
<form (submit)="onSubmit($event)">
```

### 4. Two-Way Binding (Component ↔ Template)
Sync data between component and template:
```html
<input [(ngModel)]="username">
<p>Hello, {{ username }}!</p>
```

## 2. Hands-On Example: Interactive User Profile

Let's create an interactive user profile component:

### Step 1: Update app.component.ts
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  // User profile data
  user = {
    name: 'John Doe',
    email: 'john@example.com',
    age: 25,
    isActive: true
  };

  // Form data
  newName = '';
  newEmail = '';

  // UI state
  isEditing = false;
  message = '';

  // Image properties
  userImage = 'https://via.placeholder.com/150';
  imageAlt = 'User Avatar';

  // Event handlers
  toggleEdit() {
    this.isEditing = !this.isEditing;
    if (this.isEditing) {
      this.newName = this.user.name;
      this.newEmail = this.user.email;
    }
  }

  saveProfile() {
    if (this.newName.trim() && this.newEmail.trim()) {
      this.user.name = this.newName;
      this.user.email = this.newEmail;
      this.isEditing = false;
      this.message = 'Profile updated successfully!';
      setTimeout(() => this.message = '', 3000);
    }
  }

  cancelEdit() {
    this.isEditing = false;
    this.newName = '';
    this.newEmail = '';
  }

  onImageError() {
    this.userImage = 'https://via.placeholder.com/150?text=No+Image';
  }

  onKeyUp(event: any) {
    console.log('Key pressed:', event.key);
  }

  incrementAge() {
    this.user.age++;
  }

  resetProfile() {
    this.user = {
      name: 'John Doe',
      email: 'john@example.com',
      age: 25,
      isActive: true
    };
    this.message = 'Profile reset to default!';
    setTimeout(() => this.message = '', 3000);
  }
}
```

### Step 2: Update app.component.html
```html
<div class="container">
  <h1>User Profile Manager</h1>

  <!-- Success/Info Messages -->
  <div class="message" *ngIf="message">
    {{ message }}
  </div>

  <!-- User Profile Display -->
  <div class="profile-card">
    <!-- Profile Image with Property Binding -->
    <img 
      [src]="userImage" 
      [alt]="imageAlt"
      (error)="onImageError()"
      class="profile-image">

    <div class="profile-info">
      <!-- Display Mode -->
      <div *ngIf="!isEditing">
        <h2>{{ user.name }}</h2>
        <p><strong>Email:</strong> {{ user.email }}</p>
        <p><strong>Age:</strong> {{ user.age }}</p>
        <p>
          <strong>Status:</strong> 
          <span [class.active]="user.isActive" [class.inactive]="!user.isActive">
            {{ user.isActive ? 'Active' : 'Inactive' }}
          </span>
        </p>
      </div>

      <!-- Edit Mode -->
      <div *ngIf="isEditing">
        <h2>Edit Profile</h2>
        <div class="form-group">
          <label>Name:</label>
          <input 
            type="text" 
            [(ngModel)]="newName"
            (keyup)="onKeyUp($event)"
            placeholder="Enter your name">
        </div>
        
        <div class="form-group">
          <label>Email:</label>
          <input 
            type="email" 
            [(ngModel)]="newEmail"
            placeholder="Enter your email">
        </div>

        <div class="form-group">
          <label>
            <input 
              type="checkbox" 
              [(ngModel)]="user.isActive">
            Active Status
          </label>
        </div>
      </div>
    </div>
  </div>

  <!-- Action Buttons -->
  <div class="actions">
    <!-- Toggle Edit Mode -->
    <button 
      *ngIf="!isEditing"
      (click)="toggleEdit()"
      class="btn btn-primary">
      Edit Profile
    </button>

    <!-- Edit Mode Buttons -->
    <div *ngIf="isEditing">
      <button 
        (click)="saveProfile()"
        [disabled]="!newName.trim() || !newEmail.trim()"
        class="btn btn-success">
        Save Changes
      </button>
      
      <button 
        (click)="cancelEdit()"
        class="btn btn-secondary">
        Cancel
      </button>
    </div>

    <!-- Other Actions -->
    <button 
      (click)="incrementAge()"
      class="btn btn-info">
      Celebrate Birthday! 🎂
    </button>

    <button 
      (click)="resetProfile()"
      class="btn btn-warning">
      Reset Profile
    </button>
  </div>

  <!-- Interactive Demo Section -->
  <div class="demo-section">
    <h3>Data Binding Examples</h3>
    
    <!-- Two-way Binding Demo -->
    <div class="binding-demo">
      <label>Type something:</label>
      <input [(ngModel)]="message" placeholder="Type here...">
      <p>You typed: {{ message }}</p>
    </div>

    <!-- Property Binding Demo -->
    <div class="binding-demo">
      <label>Button State:</label>
      <button [disabled]="message.length < 3">
        {{ message.length < 3 ? 'Type 3+ chars to enable' : 'Enabled!' }}
      </button>
    </div>
  </div>
</div>
```

### Step 3: Update app.component.css
```css
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

.message {
  background-color: #d4edda;
  border: 1px solid #c3e6cb;
  color: #155724;
  padding: 12px;
  margin-bottom: 20px;
  border-radius: 4px;
}

.profile-card {
  display: flex;
  background: white;
  border-radius: 8px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  padding: 20px;
  margin-bottom: 20px;
}

.profile-image {
  width: 150px;
  height: 150px;
  border-radius: 50%;
  object-fit: cover;
  margin-right: 20px;
  border: 3px solid #e0e0e0;
}

.profile-info {
  flex: 1;
}

.profile-info h2 {
  margin-top: 0;
  color: #333;
}

.active {
  color: #28a745;
  font-weight: bold;
}

.inactive {
  color: #dc3545;
  font-weight: bold;
}

.form-group {
  margin-bottom: 15px;
}

.form-group label {
  display: block;
  margin-bottom: 5px;
  font-weight: bold;
}

.form-group input[type="text"],
.form-group input[type="email"] {
  width: 100%;
  padding: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 14px;
}

.form-group input[type="checkbox"] {
  margin-right: 8px;
}

.actions {
  margin-bottom: 30px;
}

.btn {
  padding: 10px 16px;
  margin: 5px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
  font-size: 14px;
  transition: background-color 0.3s;
}

.btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-primary {
  background-color: #007bff;
  color: white;
}

.btn-primary:hover:not(:disabled) {
  background-color: #0056b3;
}

.btn-success {
  background-color: #28a745;
  color: white;
}

.btn-success:hover:not(:disabled) {
  background-color: #1e7e34;
}

.btn-secondary {
  background-color: #6c757d;
  color: white;
}

.btn-secondary:hover {
  background-color: #545b62;
}

.btn-info {
  background-color: #17a2b8;
  color: white;
}

.btn-info:hover {
  background-color: #117a8b;
}

.btn-warning {
  background-color: #ffc107;
  color: #212529;
}

.btn-warning:hover {
  background-color: #e0a800;
}

.demo-section {
  background-color: #f8f9fa;
  padding: 20px;
  border-radius: 8px;
  margin-top: 20px;
}

.binding-demo {
  margin-bottom: 15px;
  padding: 15px;
  background: white;
  border-radius: 4px;
  border-left: 4px solid #007bff;
}

.binding-demo label {
  display: block;
  margin-bottom: 8px;
  font-weight: bold;
}

.binding-demo input {
  width: 100%;
  padding: 8px;
  margin-bottom: 8px;
  border: 1px solid #ddd;
  border-radius: 4px;
}
```

### Step 4: Enable Two-Way Binding
To use `[(ngModel)]`, you need to import FormsModule in your app.module.ts:

```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms';

import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    AppRoutingModule,
    FormsModule  // Add this for ngModel
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

## 3. Event Binding Deep Dive

### Common Events
```html
<!-- Mouse Events -->
<button (click)="onClick()">Click</button>
<div (mouseenter)="onMouseEnter()" (mouseleave)="onMouseLeave()">Hover me</div>

<!-- Keyboard Events -->
<input (keyup)="onKeyUp($event)" (keydown)="onKeyDown($event)">
<input (keyup.enter)="onEnterKey()">  <!-- Specific key -->

<!-- Form Events -->
<form (submit)="onSubmit($event)">
  <input (focus)="onFocus()" (blur)="onBlur()">
</form>

<!-- Custom Events -->
<app-child (customEvent)="onCustomEvent($event)"></app-child>
```

### Event Object
Access the event object with `$event`:
```typescript
onKeyUp(event: KeyboardEvent) {
  console.log('Key:', event.key);
  console.log('Value:', (event.target as HTMLInputElement).value);
}

onSubmit(event: Event) {
  event.preventDefault(); // Prevent default form submission
  // Handle form submission
}
```

## 4. Template Reference Variables

Access DOM elements directly in your template:

```html
<!-- Create template reference variable -->
<input #nameInput type="text" placeholder="Enter name">
<button (click)="greet(nameInput.value)">Greet</button>

<!-- Use with ngModel -->
<input #emailInput="ngModel" [(ngModel)]="email" required>
<p *ngIf="emailInput.invalid && emailInput.touched">
  Please enter a valid email
</p>
```

## 5. Practice Exercises

### Exercise 1: Calculator
Create a simple calculator component:
```typescript
// Add to your component
num1 = 0;
num2 = 0;
result = 0;

calculate(operation: string) {
  switch(operation) {
    case '+': this.result = this.num1 + this.num2; break;
    case '-': this.result = this.num1 - this.num2; break;
    case '*': this.result = this.num1 * this.num2; break;
    case '/': this.result = this.num2 !== 0 ? this.num1 / this.num2 : 0; break;
  }
}
```

### Exercise 2: Color Picker
Create a component that changes background color:
```html
<div [style.background-color]="selectedColor" class="color-box">
  Background Color: {{ selectedColor }}
</div>

<button 
  *ngFor="let color of colors" 
  (click)="selectedColor = color"
  [style.background-color]="color"
  class="color-btn">
  {{ color }}
</button>
```

## 6. Key Takeaways

1. **Four types of binding**: Interpolation, Property, Event, Two-way
2. **Event handling**: Use `(event)="handler()"` syntax
3. **Property binding**: Use `[property]="value"` syntax
4. **Two-way binding**: Requires FormsModule and uses `[(ngModel)]`
5. **Template references**: Use `#variable` to reference DOM elements
6. **Event object**: Access with `$event` parameter

## 7. Common Pitfalls

1. **Forgetting FormsModule**: Required for `[(ngModel)]`
2. **Event handler typos**: `(click)` not `(onclick)`
3. **Missing parentheses**: `(click)="method()"` not `(click)="method"`
4. **Wrong bracket types**: `[property]` for binding, `(event)` for events

## What's Next?

In Lesson 3, we'll explore:
- Creating and using services
- Dependency injection
- HTTP client for API calls
- Observables and async data

Great work mastering data binding and events! 🚀
