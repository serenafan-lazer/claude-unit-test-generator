# Unit Testing Patterns

This document outlines the patterns and best practices for writing unit tests in this Shopify theme project.

## Test Framework

**Vitest** - Fast, Vite-native unit test framework
- Fast execution with Vite's transform pipeline
- Compatible with Jest API
- Built-in coverage with v8
- Happy DOM for fast DOM environment

## Project Structure

```
frontend/js/
├── components/           # Regular component functions
├── islands/              # Web components (custom elements)
├── utils/                # Utility functions
├── helpers.ts            # Helper functions
└── tests/
    ├── setup.ts          # Global test setup
    └── unit/
        ├── components/   # Component tests
        ├── islands/      # Island tests
        ├── utils/        # Utility tests
        └── helpers/      # Helper tests
```

## Test File Naming

- Source: `country-switcher.ts`
- Test: `country-switcher.test.ts`

**Location:**
- `frontend/js/components/foo.ts` → `frontend/js/tests/unit/components/foo.test.ts`
- `frontend/js/islands/bar.ts` → `frontend/js/tests/unit/islands/bar.test.ts`
- `frontend/js/utils/baz.ts` → `frontend/js/tests/unit/utils/baz.test.ts`

## Test Patterns by Type

### 1. Utility Function Tests

**Characteristics:**
- Pure functions
- No side effects
- No DOM interaction
- Deterministic output

**Template:**
```typescript
import { describe, it, expect } from 'vitest';
import { handleize } from '../helpers';

describe('handleize', () => {
  it('should convert to kebab-case', () => {
    expect(handleize('Hello World')).toBe('hello-world');
  });

  it('should handle edge cases', () => {
    expect(handleize('')).toBe('');
    expect(handleize('   ')).toBe('');
  });

  it('should remove special characters', () => {
    expect(handleize('Test (2023)')).toBe('test-2023');
  });
});
```

**Focus:**
- Test return values
- Test edge cases (null, undefined, empty)
- Test boundary conditions
- No mocking needed (usually)

### 2. Component Initialization Function Tests

**Characteristics:**
- Query DOM elements
- Set up event listeners
- Side effects (DOM manipulation)
- Requires DOM environment

**Template:**
```typescript
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
import { fireEvent } from '@testing-library/dom';
import { initializeCountrySwitcher } from '../components/country-switcher';

describe('initializeCountrySwitcher', () => {
  beforeEach(() => {
    // Setup DOM
    document.body.innerHTML = `
      <div data-country-switcher>
        <button data-country-switcher-toggle>Toggle</button>
        <div data-country-switcher-dropdown class="hidden"></div>
      </div>
    `;

    vi.clearAllMocks();
  });

  afterEach(() => {
    document.body.innerHTML = '';
  });

  it('should initialize component', () => {
    initializeCountrySwitcher();

    const toggle = document.querySelector('[data-country-switcher-toggle]');
    expect(toggle).toBeTruthy();
  });

  it('should handle user interactions', () => {
    initializeCountrySwitcher();

    const toggle = document.querySelector('[data-country-switcher-toggle]') as HTMLButtonElement;
    const dropdown = document.querySelector('[data-country-switcher-dropdown]') as HTMLElement;

    fireEvent.click(toggle);

    expect(dropdown.classList.contains('hidden')).toBe(false);
  });

  it('should warn if elements not found', () => {
    const warnSpy = vi.spyOn(console, 'warn').mockImplementation(() => {});

    document.body.innerHTML = '<div>Empty</div>';
    initializeCountrySwitcher();

    expect(warnSpy).toHaveBeenCalled();
    warnSpy.mockRestore();
  });
});
```

**Focus:**
- DOM setup in beforeEach
- Event simulation with @testing-library/dom
- Console spy for warnings
- Cleanup in afterEach

### 3. Web Component (Custom Element) Tests

**Characteristics:**
- Extends HTMLElement
- Has lifecycle methods
- Self-contained
- Event-driven

**Template:**
```typescript
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
import { fireEvent } from '@testing-library/dom';
import { MobileNavigation } from '../islands/mobile-navigation';

// Mock dependencies
vi.mock('../helpers', () => ({
  handleize: (str: string) => str.toLowerCase().replace(/\s+/g, '-'),
}));

describe('MobileNavigation', () => {
  beforeEach(() => {
    // Register custom element (only once)
    if (!customElements.get('mobile-navigation')) {
      customElements.define('mobile-navigation', MobileNavigation);
    }

    // Setup DOM
    document.body.innerHTML = `
      <button data-mobile-menu-trigger>Menu</button>
      <mobile-navigation>
        <div data-mobile-menu-drawer></div>
        <button data-mobile-menu-close>Close</button>
      </mobile-navigation>
    `;

    vi.clearAllMocks();
    vi.useFakeTimers();
  });

  afterEach(() => {
    document.body.innerHTML = '';
    vi.clearAllMocks();
    vi.useRealTimers();
  });

  describe('lifecycle', () => {
    it('should initialize on connectedCallback', () => {
      const element = document.querySelector('mobile-navigation');
      expect(element).toBeTruthy();
    });

    it('should cleanup on disconnectedCallback', () => {
      const element = document.querySelector('mobile-navigation') as MobileNavigation;
      element.remove();
      expect(document.querySelector('mobile-navigation')).toBeFalsy();
    });
  });

  describe('interactions', () => {
    it('should open on trigger click', () => {
      const trigger = document.querySelector('[data-mobile-menu-trigger]') as HTMLButtonElement;

      fireEvent.click(trigger);

      expect(trigger.getAttribute('aria-expanded')).toBe('true');
    });
  });
});
```

**Focus:**
- Custom element registration (check before defining)
- Lifecycle testing (connectedCallback, disconnectedCallback)
- Timer mocking for animations
- External dependency mocking

## Common Patterns

### DOM Setup

```typescript
beforeEach(() => {
  // Start with clean slate
  document.body.innerHTML = '';

  // Add required HTML
  document.body.innerHTML = `
    <div data-component>
      <!-- your markup -->
    </div>
  `;
});
```

### DOM Cleanup

```typescript
afterEach(() => {
  // Clear all DOM
  document.body.innerHTML = '';

  // Clear mocks
  vi.clearAllMocks();

  // Clear timers if using fake timers
  vi.clearAllTimers();
});
```

### Event Simulation

```typescript
import { fireEvent } from '@testing-library/dom';

// Click
const button = document.querySelector('button');
fireEvent.click(button);

// Keyboard
fireEvent.keyDown(document, { key: 'Escape' });
fireEvent.keyDown(input, { key: 'Enter' });

// Input
const input = document.querySelector('input');
fireEvent.input(input, { target: { value: 'test' } });
```

### Timer Mocking

```typescript
beforeEach(() => {
  vi.useFakeTimers();
});

afterEach(() => {
  vi.useRealTimers();
});

it('should delay action', () => {
  // ... setup ...

  // Advance time
  vi.advanceTimersByTime(100);

  // ... assertions ...
});

// Or run all timers
vi.runAllTimers();

// Or run only pending timers
vi.runOnlyPendingTimers();
```

### Mocking window.location

```typescript
it('should navigate', () => {
  const setHrefSpy = vi.fn();

  Object.defineProperty(window.location, 'href', {
    set: setHrefSpy,
    configurable: true,
  });

  // ... code that sets location.href ...

  expect(setHrefSpy).toHaveBeenCalledWith('/new-url');
});
```

### Mocking fetch

```typescript
it('should fetch data', async () => {
  const mockData = { id: 1, name: 'Test' };

  global.fetch = vi.fn().mockResolvedValue({
    ok: true,
    json: async () => mockData,
  });

  // ... code that calls fetch ...

  expect(fetch).toHaveBeenCalledWith('/api/endpoint');
});
```

### Mocking localStorage

```typescript
beforeEach(() => {
  const localStorageMock = {
    getItem: vi.fn(),
    setItem: vi.fn(),
    removeItem: vi.fn(),
    clear: vi.fn(),
  };

  global.localStorage = localStorageMock as any;
});

afterEach(() => {
  vi.clearAllMocks();
});

it('should save to localStorage', () => {
  // ... code that uses localStorage ...

  expect(localStorage.setItem).toHaveBeenCalledWith('key', 'value');
});
```

### Console Spies

```typescript
it('should warn user', () => {
  const warnSpy = vi.spyOn(console, 'warn').mockImplementation(() => {});

  // ... code that calls console.warn ...

  expect(warnSpy).toHaveBeenCalledWith('Warning message');

  warnSpy.mockRestore();
});
```

## Anti-Patterns to Avoid

### ❌ Missing Cleanup

```typescript
// BAD - No cleanup
it('should work', () => {
  document.body.innerHTML = '<div>Test</div>';
  // ... test ...
  // Missing cleanup!
});
```

```typescript
// GOOD - Proper cleanup
afterEach(() => {
  document.body.innerHTML = '';
});

it('should work', () => {
  document.body.innerHTML = '<div>Test</div>';
  // ... test ...
});
```

### ❌ Global State Pollution

```typescript
// BAD - Modifies global without cleanup
it('should work', () => {
  window.myGlobal = 'test';
  // ... test ...
  // Missing cleanup!
});
```

```typescript
// GOOD - Cleans up global state
it('should work', () => {
  const original = window.myGlobal;
  window.myGlobal = 'test';
  // ... test ...
  window.myGlobal = original;
});
```

### ❌ Testing Implementation Details

```typescript
// BAD - Accessing private properties
it('should work', () => {
  const component = new MyComponent();
  expect(component['privateMethod']).toBeDefined();
});
```

```typescript
// GOOD - Testing public behavior
it('should work', () => {
  const component = new MyComponent();
  expect(component.publicMethod()).toBe(expected);
});
```

### ❌ Not Mocking Readonly Properties

```typescript
// BAD - Will throw error
it('should navigate', () => {
  window.location.href = '/new-url'; // Error: readonly!
});
```

```typescript
// GOOD - Proper mocking
it('should navigate', () => {
  const setHrefSpy = vi.fn();
  Object.defineProperty(window.location, 'href', {
    set: setHrefSpy,
    configurable: true,
  });

  // ... code ...

  expect(setHrefSpy).toHaveBeenCalledWith('/new-url');
});
```

## Coverage Goals

- **Lines:** 70%+ (enforced by vitest.config.ts)
- **Functions:** 60%+
- **Branches:** 60%+
- **Statements:** 70%+

## Running Tests

```bash
# Run all unit tests
npm run test:unit

# Run with UI
npm run test:unit:ui

# Run once (no watch)
npm run test:unit:run

# Run with coverage
npm run test:unit:coverage

# Run specific test
npm test -- country-switcher.test.ts

# Run in watch mode
npm run test:unit
```

## Best Practices

1. **Isolate Tests** - Each test should be independent
2. **Clean Up** - Always clean up DOM, mocks, timers
3. **Be Deterministic** - Tests should always produce same results
4. **Test Behavior** - Not implementation details
5. **Use Descriptive Names** - Test names should explain what they test
6. **Keep Tests Fast** - Mock external dependencies
7. **One Assertion Focus** - Each test should focus on one thing
8. **Arrange-Act-Assert** - Follow AAA pattern

## Resources

- [Vitest Documentation](https://vitest.dev/)
- [Testing Library](https://testing-library.com/)
- [Happy DOM](https://github.com/capricorn86/happy-dom)
