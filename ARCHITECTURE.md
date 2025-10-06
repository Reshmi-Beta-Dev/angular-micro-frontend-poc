# Micro Frontend Architecture Documentation

## Overview

This document describes the technical architecture of the Angular Micro Frontend Proof of Concept, demonstrating how different Angular versions can coexist in a single application using Webpack Module Federation.

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Browser                                  │
├─────────────────────────────────────────────────────────────┤
│  Shell Application (Angular 17)                             │
│  ├── Module Federation Host                                 │
│  ├── Routing Orchestration                                  │
│  ├── Shared Component Library                               │
│  └── Tailwind CSS + Material 17                            │
├─────────────────────────────────────────────────────────────┤
│  Remote Application (Angular 16)                            │
│  ├── Module Federation Remote                               │
│  ├── Module-based Routing                                   │
│  └── Material 16 Components                                 │
└─────────────────────────────────────────────────────────────┘
```

### Module Federation Flow

1. **Host Initialization**:
   - Shell loads and initializes
   - Module Federation manifest loaded
   - Remote entry points discovered

2. **Route Resolution**:
   - User navigates to `/mfe1`
   - Host resolves remote application
   - Dynamic import loads remote module

3. **Module Loading**:
   - Remote module exposed via `./Module`
   - Host loads entire remote module with routing
   - Shared dependencies resolved

## Technical Implementation

### 1. Host Application (Shell)

**Technology Stack**:
- Angular 17 (Standalone Components)
- Nx Monorepo
- Tailwind CSS
- Angular Material 17
- Webpack Module Federation

**Key Files**:
- `shell/module-federation.config.ts` - Module Federation configuration
- `shell/src/app/app.routes.ts` - Dynamic routing setup
- `shell/src/app/app.config.ts` - Application configuration

**Module Federation Configuration**:
```typescript
const config: ModuleFederationConfig = {
  name: 'shell',
  remotes: [['angular16-remote', 'http://localhost:4300/remoteEntry.js']],
};
```

**Dynamic Routing Implementation**:
```typescript
export const appRoutes: Route[] = [
  {
    path: 'mfe1',
    loadChildren: () =>
      loadRemoteModule('angular16-remote', './Module').then((m: any) => m.AppModule),
  },
];
```

### 2. Remote Application (Legacy Remote)

**Technology Stack**:
- Angular 16 (NgModule-based)
- Angular Material 16
- Webpack Module Federation
- Independent package.json

**Key Files**:
- `legacy-remote/webpack.config.js` - Module Federation remote config
- `legacy-remote/src/app/app.module.ts` - Exposed module
- `legacy-remote/src/app/app-routing.module.ts` - Remote routing configuration

**Module Federation Configuration**:
```javascript
module.exports = withModuleFederationPlugin({
  name: 'angular16-remote',
  exposes: {
    './Module': './src/app/app.module.ts',
  },
  shared: {
    ...shareAll({ singleton: true, strictVersion: true, requiredVersion: 'auto' }),
  },
});
```

### 3. Shared Component Library

**Technology Stack**:
- Angular 17 (Standalone Components)
- Angular Material 17
- Nx Library

**Implementation**:
```typescript
@Component({
  selector: 'lib-shared-ui',
  imports: [MatButtonModule, MatCardModule, MatIconModule],
  templateUrl: './shared-ui.html',
  styleUrl: './shared-ui.css',
})
export class SharedUi {
  title = 'Shared UI Component (Angular 17 + Material 17)';
}
```

## Build Process Isolation & Webpack Considerations

### Webpack Version Management
**Critical Consideration**: Different Angular versions use different webpack versions, which can cause build conflicts in production.

#### Current Setup
- **Host (Angular 17)**: Uses Nx's webpack config with Module Federation
- **Remote (Angular 16)**: Uses Angular CLI's webpack config with Module Federation

#### Potential Issues
1. **Webpack Version Conflicts**: Angular 16 and 17 may use incompatible webpack versions
2. **Module Federation Plugin Versions**: Different versions of `@angular-architects/module-federation`
3. **Build Process Conflicts**: Both apps trying to use the same build tools simultaneously

#### Solutions for Production

##### Option 1: Isolated Build Processes
```bash
# Host builds with Nx
npx nx build shell

# Remote builds with Angular CLI
cd legacy-remote && npm run build
```

##### Option 2: Docker Containerization
```dockerfile
# Each app in separate container
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
```

##### Option 3: Version Alignment
- Ensure compatible webpack versions across all apps
- Use same Module Federation plugin version
- Align Node.js versions

##### Option 4: Separate CI/CD Pipelines
- Host: Nx-based build pipeline
- Remote: Angular CLI-based build pipeline
- Deploy independently with Module Federation runtime integration

### Module vs Component Exposure

#### Module Exposure (Current Implementation)
```javascript
// Remote exposes entire module
exposes: {
  './Module': './src/app/app.module.ts',
}

// Host loads module
loadChildren: () => loadRemoteModule('angular16-remote', './Module').then(m => m.AppModule)
```

**Advantages:**
- Better compatibility across Angular versions
- Handles routing and dependencies automatically
- More traditional Angular architecture
- Easier to manage shared dependencies

#### Component Exposure (Previous Implementation)
```javascript
// Remote exposes component
exposes: {
  './Component': './src/app/app.component.ts',
}

// Host loads component with manual routing
loadChildren: () => loadRemoteModule('angular16-remote', './Component').then(m => [
  { path: '', component: m.AppComponent },
  { path: 'details/:id', component: m.AppComponent }
])
```

**Disadvantages:**
- Requires manual routing configuration
- Potential issues with standalone components across versions
- More complex dependency management

## Dependency Management

### Version Isolation Strategy

1. **Separate package.json Files**:
   - Root: Host dependencies (Angular 17, Material 17)
   - `legacy-remote/`: Remote dependencies (Angular 16, Material 16)

2. **Shared Dependencies**:
   - Core Angular packages shared as singletons
   - `strictVersion: false` allows version flexibility
   - Zone.js and RxJS shared for consistency

3. **Isolated Dependencies**:
   - Angular Material versions isolated per application
   - Tailwind CSS only in host
   - No cross-version conflicts

### Dependency Graph

```
Host Dependencies:
├── @angular/core@17
├── @angular/material@17
├── tailwindcss
└── shared: zone.js, rxjs, tslib

Remote Dependencies:
├── @angular/core@16
├── @angular/material@16
└── shared: zone.js, rxjs, tslib
```

## Communication Patterns

### 1. Route-Based Communication

- Host controls top-level routing
- Remote handles internal routing
- URL-based state management

### 2. Component Sharing

- Host exposes shared components
- Remote can consume shared components
- Type-safe component interfaces

### 3. Event Communication

- Custom events for cross-application communication
- Angular services for shared state
- RxJS observables for reactive patterns

## Performance Considerations

### 1. Lazy Loading

- Remote applications loaded on demand
- Code splitting at route level
- Reduced initial bundle size

### 2. Caching Strategy

- Module Federation runtime caching
- Shared dependency caching
- Browser cache optimization

### 3. Bundle Optimization

- Tree shaking for unused code
- Shared dependency deduplication
- Compression and minification

## Security Considerations

### 1. Module Federation Security

- Trusted remote sources only
- Content Security Policy (CSP)
- Same-origin policy considerations

### 2. Dependency Security

- Regular security audits
- Dependency version management
- Vulnerability scanning

## Deployment Architecture

### Development Environment

```
┌─────────────────┐    ┌─────────────────┐
│   Host (4200)   │    │  Remote (4300)  │
│                 │    │                 │
│  Angular 17     │    │  Angular 16     │
│  Module Fed     │◄───┤  Module Fed     │
│  Host           │    │  Remote         │
└─────────────────┘    └─────────────────┘
```

### Production Environment

```
┌─────────────────────────────────────────┐
│            CDN/Reverse Proxy            │
├─────────────────────────────────────────┤
│  Host Application (Angular 17)          │
│  ├── Static Assets                      │
│  ├── Module Federation Manifest         │
│  └── Remote Entry Points                │
├─────────────────────────────────────────┤
│  Remote Application (Angular 16)        │
│  ├── Static Assets                      │
│  └── Exposed Components                 │
└─────────────────────────────────────────┘
```

## Monitoring and Observability

### 1. Performance Monitoring

- Bundle size tracking
- Load time metrics
- Runtime performance

### 2. Error Tracking

- Cross-application error boundaries
- Module Federation error handling
- User experience monitoring

### 3. Analytics

- Route navigation tracking
- Component usage analytics
- User interaction patterns

## Future Enhancements

### 1. Advanced Features

- State management across applications
- Real-time communication
- Offline support

### 2. Developer Experience

- Hot module replacement
- Development tools integration
- Testing strategies

### 3. Scalability

- Multiple remote applications
- Dynamic remote loading
- Micro frontend orchestration

## Conclusion

This architecture successfully demonstrates:

1. **Version Coexistence**: Angular 17 and 16 applications working together
2. **Material Compatibility**: Different Material versions without conflicts
3. **Dynamic Loading**: On-demand remote application loading
4. **Shared Components**: Cross-application component sharing
5. **Isolated Dependencies**: Independent dependency management

The implementation provides a solid foundation for micro frontend architectures while maintaining development velocity and code quality.
