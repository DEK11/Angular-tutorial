# Lesson 1: Getting Started with Angular

## Learning Objectives
By the end of this lesson, you will:
- Understand what Angular is and why it's useful
- Set up your development environment
- Create your first Angular application
- Understand the basic project structure
- Create and modify your first component

## 1. What is Angular?

Angular is a platform and framework for building single-page client applications using HTML and TypeScript. Key features:

- **Component-based**: Build encapsulated components that manage their own state
- **TypeScript**: Strongly typed superset of JavaScript
- **Declarative templates**: HTML templates with Angular markup
- **Dependency injection**: Built-in dependency injection framework
- **End-to-end tooling**: From creation to testing to deployment

## 2. Setting Up Your Environment

### Prerequisites
- Node.js (version 18 or higher)
- npm (comes with Node.js)
- A code editor (VS Code recommended)

### Install Angular CLI
```bash
# Install Angular CLI globally
npm install -g @angular/cli

# Verify installation
ng version
```

## 3. Creating Your First Angular App

```bash
# Create a new Angular application
ng new my-first-app --routing --style=css

# Navigate into the project
cd my-first-app

# Start the development server
ng serve

# Open your browser to http://localhost:4200
```

## 4. Understanding the Project Structure

```
my-first-app/
├── src/
│   ├── app/
│   │   ├── app.component.ts      # Root component
│   │   ├── app.component.html    # Root template
│   │   ├── app.component.css     # Root styles
│   │   ├── app.component.spec.ts # Unit tests
│   │   └── app.module.ts         # Root module
│   ├── assets/                   # Static assets
│   ├── environments/             # Environment configs
│   ├── index.html               # Main HTML file
│   └── main.ts                  # Application entry point
├── angular.json                 # Angular CLI config
├── package.json                 # Dependencies
└── tsconfig.json               # TypeScript config
```

## 5. Your First Component

Let's examine the default `app.component.ts`:

```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'my-first-app';
}
```

### Component Breakdown:
- **@Component**: Decorator that marks a class as an Angular component
- **selector**: HTML tag that represents this component
- **templateUrl**: Path to the HTML template
- **styleUrls**: Array of CSS files for styling
- **title**: Component property that can be used in the template

## 6. Modifying Your Component

Let's create a simple greeting component:

### Step 1: Update app.component.ts
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  title = 'My First Angular App';
  message = 'Welcome to Angular!';
  currentDate = new Date();
}
```

### Step 2: Update app.component.html
```html
<div class="container">
  <h1>{{ title }}</h1>
  <p>{{ message }}</p>
  <p>Today is: {{ currentDate | date:'fullDate' }}</p>
  
  <div class="info-box">
    <h2>What you've learned:</h2>
    <ul>
      <li>How to set up an Angular project</li>
      <li>Basic project structure</li>
      <li>How to create and modify components</li>
      <li>String interpolation with {{ }}</li>
      <li>Using Angular pipes for formatting</li>
    </ul>
  </div>
</div>
```

### Step 3: Update app.component.css
```css
.container {
  max-width: 800px;
  margin: 0 auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

h1 {
  color: #dd0031;
  text-align: center;
  margin-bottom: 20px;
}

p {
  font-size: 18px;
  line-height: 1.6;
}

.info-box {
  background-color: #f0f0f0;
  border-left: 4px solid #dd0031;
  padding: 20px;
  margin-top: 30px;
}

.info-box h2 {
  color: #333;
  margin-top: 0;
}

.info-box ul {
  margin: 15px 0;
}

.info-box li {
  margin: 8px 0;
  padding-left: 5px;
}
```

## 7. Key Concepts Learned

### String Interpolation
Use `{{ }}` to display component properties in templates:
```html
<p>{{ message }}</p>
```

### Pipes
Transform data in templates using pipes:
```html
<p>{{ currentDate | date:'fullDate' }}</p>
```

Common pipes:
- `date`: Format dates
- `currency`: Format currency
- `uppercase/lowercase`: Change text case
- `json`: Display objects as JSON

## 8. Practice Exercise

Create a personal info component:

1. Add these properties to your component:
```typescript
name = 'Your Name';
age = 25;
hobbies = ['Reading', 'Coding', 'Gaming'];
```

2. Display them in your template:
```html
<div class="personal-info">
  <h3>About Me</h3>
  <p>Name: {{ name }}</p>
  <p>Age: {{ age }}</p>
  <h4>Hobbies:</h4>
  <ul>
    <li *ngFor="let hobby of hobbies">{{ hobby }}</li>
  </ul>
</div>
```

## 9. What's Next?

In Lesson 2, we'll dive deeper into:
- Data binding types
- Event handling
- Component communication
- Template syntax and directives

## Troubleshooting

### Common Issues:
1. **Port 4200 already in use**: Use `ng serve --port 4201`
2. **Angular CLI not found**: Reinstall with `npm install -g @angular/cli`
3. **Node version issues**: Ensure Node.js 18+ is installed

### Helpful Commands:
```bash
ng serve              # Start development server
ng build              # Build the project
ng generate component # Create a new component
ng test               # Run unit tests
ng help               # Show available commands
```

Great job completing Lesson 1! You now have a solid foundation in Angular basics. 🎉
