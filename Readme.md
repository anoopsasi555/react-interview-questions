# React.js Interview Questions & Answers (React 19 Modern Edition)

## Table of Contents

- [Core Concepts](#core-concepts)
- [React 19 New Features](#react-19-new-features)
- [Components & Props](#components--props)
- [State & Lifecycle](#state--lifecycle)
- [Hooks](#hooks)
- [Performance Optimization](#performance-optimization)
- [Routing](#routing)
- [State Management (Redux Toolkit)](#state-management-redux-toolkit)
- [Vite & Modern Tooling](#vite--modern-tooling)
- [Testing with Vitest](#testing-with-vitest)
- [Advanced Patterns](#advanced-patterns)
- [Security](#security)
- [Architecture & Best Practices](#architecture--best-practices)

---

## React 19 New Features

### 1. What are the major new features in React 19?
React 19 introduces several significant improvements:
- **React Compiler**: Automatic memoization and optimization
- **Actions**: Simplified data handling with async transitions
- **Document Metadata**: Built-in support for `<title>`, `<meta>`, and `<link>` tags
- **Asset Loading**: Improved resource loading with preloading
- **Web Components**: Enhanced compatibility
- **Improved Hooks**: New `use()` hook and hook stability improvements

### 2. Explain the React Compiler and how it works
The React Compiler automatically optimizes React code by:
- Automatically memoizing components and values
- Reducing unnecessary re-renders
- Optimizing hook dependencies
- Working at compile time rather than runtime

```jsx
// Before React 19: Manual memoization
const ExpensiveComponent = React.memo(({ data }) => {
  const result = useMemo(() => expensiveCalculation(data), [data]);
  return <div>{result}</div>;
});

// With React Compiler: Automatic optimization
const ExpensiveComponent = ({ data }) => {
  const result = expensiveCalculation(data); // Automatically memoized
  return <div>{result}</div>;
};
```

### 3. What are Actions in React 19?
Actions provide a simplified way to handle data mutations and async operations:

```jsx
import { useActionState } from 'react';

function UpdateForm() {
  const [state, formAction, isPending] = useActionState(
    async (previousState, formData) => {
      const name = formData.get('name');
      await updateName(name);
      return { message: `Name updated to ${name}` };
    },
    { message: '' }
  );

  return (
    <form action={formAction}>
      <input name="name" />
      <button type="submit" disabled={isPending}>
        {isPending ? 'Updating...' : 'Update'}
      </button>
      {state.message && <p>{state.message}</p>}
    </form>
  );
}
```

### 4. How does Document Metadata work in React 19?
React 19 allows rendering `<title>`, `<meta>`, and `<link>` tags anywhere in components:

```jsx
function BlogPost({ post }) {
  return (
    <article>
      <title>{post.title}</title>
      <meta name="description" content={post.excerpt} />
      <meta property="og:title" content={post.title} />
      
      <h1>{post.title}</h1>
      <p>{post.content}</p>
    </article>
  );
}
```

### 5. What is the new `use()` hook?
The `use()` hook is a new primitive that can read resources like promises and context:

```jsx
import { use } from 'react';

function UserProfile({ userPromise }) {
  // Read from a promise
  const user = use(userPromise);
  
  // Read from context (alternative to useContext)
  const theme = use(ThemeContext);
  
  return (
    <div className={theme}>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

### 6. How does asset loading work in React 19?
React 19 improves resource loading with automatic preloading:

```jsx
import { prefetchDNS, preconnect, preload, preinit } from 'react-dom';

function HomePage() {
  // Preload critical resources
  preload('/critical.css', { as: 'style' });
  preinit('/important-script.js', { as: 'script' });
  
  return (
    <div>
      <h1>Welcome</h1>
    </div>
  );
}
```

### 7. What are the improvements to Web Components support?
React 19 has better Web Components integration:

```jsx
function MyComponent() {
  return (
    <div>
      {/* Custom elements work better */}
      <my-custom-element 
        prop={value}
        onCustomEvent={(e) => console.log(e.detail)}
      >
        Content
      </my-custom-element>
    </div>
  );
}
```

### 8. How does React 19 improve hydration?
React 19 includes enhanced hydration with better error handling and performance:

```jsx
// Server
import { renderToReadableStream } from 'react-dom/server';

// Client
import { hydrateRoot } from 'react-dom/client';

// Enhanced hydration with better error recovery
hydrateRoot(document.getElementById('root'), <App />);
```

### 9. What are the changes to ref handling in React 19?
React 19 simplifies ref handling with the `ref` as a prop feature:

```jsx
function MyInput({ placeholder, ref }) {
  return <input placeholder={placeholder} ref={ref} />;
}

// Usage - ref is passed as a regular prop
<MyInput placeholder="Enter text" ref={inputRef} />
```

### 10. How does React 19 improve developer experience?
- Better error messages with component stacks
- Improved Strict Mode behaviors
- Enhanced DevTools integration
- Smoother debugging experience

---

## Core Concepts

### 11. What is React and what problems does it solve?
React is a JavaScript library for building user interfaces, particularly single-page applications. It solves:
- DOM manipulation complexity through Virtual DOM
- Code organization through component-based architecture
- State management challenges with unidirectional data flow
- Performance issues with efficient re-rendering

### 12. Explain the Virtual DOM and how it works
The Virtual DOM is a lightweight JavaScript object representing the real DOM. When state changes:
1. React creates a new Virtual DOM tree
2. Diffs it against the previous version (reconciliation)
3. Identifies the minimal changes needed
4. Updates only those parts of the real DOM

### 13. What is JSX and how does it differ from HTML?
JSX is a syntax extension that allows writing HTML-like code in JavaScript. Differences:
- Uses `className` instead of `class`
- Attributes use camelCase (`onClick`, not `onclick`)
- Self-closing tags must end with `/` (`<img />`)
- JavaScript expressions are embedded with `{}`

### 14. Describe React's component-based architecture
React applications are built from components - reusable, self-contained pieces of UI. Benefits:
- Reusability
- Separation of concerns
- Easier testing and maintenance
- Better collaboration

### 15. What is the difference between elements and components?
- **Elements**: Plain objects describing what should appear on screen
  ```jsx
  const element = <h1>Hello</h1>;
  ```
- **Components**: Functions or classes that return elements
  ```jsx
  function Welcome(props) {
    return <h1>Hello, {props.name}</h1>;
  }
  ```

### 16. Explain one-way data flow in React
Data flows from parent to child components via props. Children communicate with parents through callback functions passed as props. This unidirectional flow makes the application more predictable and easier to debug.

### 17. What are synthetic events in React?
Synthetic events are cross-browser wrappers around native browser events. They provide a consistent interface across different browsers and are pooled for performance.

### 18. How does React handle forms?
React uses controlled components where form data is handled by React state:
```jsx
function MyForm() {
  const [value, setValue] = useState('');
  
  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(value);
  };
  
  return (
    <form onSubmit={handleSubmit}>
      <input 
        type="text" 
        value={value} 
        onChange={(e) => setValue(e.target.value)} 
      />
      <button type="submit">Submit</button>
    </form>
  );
}
```

### 19. What are keys in React and why are they important?
Keys help React identify which items have changed, been added, or removed. They should be stable, predictable, and unique among siblings.

```jsx
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}
```

### 20. What are fragments and why use them?
Fragments let you group elements without adding extra DOM nodes:
```jsx
function MyComponent() {
  return (
    <>
      <ChildA />
      <ChildB />
      <ChildC />
    </>
  );
}
```

---

## Components & Props

### 21. What are the different ways to create components?
1. **Function Components** (recommended):
   ```jsx
   function Welcome(props) {
     return <h1>Hello, {props.name}</h1>;
   }
   ```

2. **Class Components**:
   ```jsx
   class Welcome extends React.Component {
     render() {
       return <h1>Hello, {this.props.name}</h1>;
     }
   }
   ```

3. **Arrow Function Components**:
   ```jsx
   const Welcome = (props) => {
     return <h1>Hello, {props.name}</h1>;
   };
   ```

### 22. What are props and how are they used?
Props (properties) are read-only inputs to components. They are passed from parent to child and should not be modified by the child component.

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

// Usage
<Welcome name="Sara" />
```

### 23. What is prop drilling and how can it be avoided?
Prop drilling is passing props through multiple layers of components. Solutions:
- **Context API**: For global data
- **Component Composition**: Pass components as props
- **State Management Libraries**: Redux Toolkit, Zustand, etc.

### 24. How to pass components as props?
You can pass components as props using:
```jsx
function Layout({ header, content }) {
  return (
    <div>
      <div className="header">{header}</div>
      <div className="content">{content}</div>
    </div>
  );
}

// Usage
<Layout 
  header={<Header title="My App" />}
  content={<MainContent />}
/>
```

### 25. What are default props?
Default props provide fallback values for props that aren't passed:
```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

Welcome.defaultProps = {
  name: 'Guest'
};
```

### 26. How to validate props with PropTypes?
```jsx
import PropTypes from 'prop-types';

function User({ name, age, email }) {
  // component logic
}

User.propTypes = {
  name: PropTypes.string.isRequired,
  age: PropTypes.number,
  email: PropTypes.shape({
    address: PropTypes.string.isRequired,
    verified: PropTypes.bool
  })
};
```

### 27. What are the differences between function and class components?
| Aspect | Function Components | Class Components |
|--------|---------------------|------------------|
| Syntax | Simpler, less code | More verbose |
| State | useState Hook | this.state |
| Lifecycle | useEffect Hook | Lifecycle methods |
| this keyword | No | Yes |
| Performance | Slightly better | Slightly worse |

### 28. What are higher-order components (HOCs)?
HOCs are functions that take a component and return a new component with enhanced functionality:
```jsx
function withLogger(WrappedComponent) {
  return function(props) {
    console.log('Rendering:', WrappedComponent.name);
    return <WrappedComponent {...props} />;
  };
}

const EnhancedComponent = withLogger(MyComponent);
```

### 29. What is the children prop?
The `children` prop allows components to pass JSX content between their opening and closing tags:
```jsx
function Card({ children }) {
  return <div className="card">{children}</div>;
}

// Usage
<Card>
  <h2>Title</h2>
  <p>Content</p>
</Card>
```

### 30. How to conditionally render components?
```jsx
function Greeting({ isLoggedIn, user }) {
  return (
    <div>
      {isLoggedIn ? (
        <UserWelcome name={user.name} />
      ) : (
        <GuestWelcome />
      )}
      {isLoggedIn && <DashboardLink />}
    </div>
  );
}
```

---

## State & Lifecycle

### 31. What is state in React?
State is data that changes over time and affects a component's rendering. Unlike props, state is managed within the component.

### 32. How to update state correctly?
Never modify state directly. Use the setter function:
```jsx
// Wrong
this.state.count = 1;

// Correct (class component)
this.setState({ count: 1 });

// Correct (function component)
const [count, setCount] = useState(0);
setCount(1);
```

### 33. What is the difference between state and props?
| Aspect | State | Props |
|--------|-------|-------|
| Mutability | Mutable | Immutable |
| Scope | Internal to component | Passed from parent |
| Purpose | Data that changes | Initial data, callbacks |

### 34. Explain the component lifecycle in class components
Main lifecycle methods:
1. **Mounting**: 
   - `constructor()`
   - `static getDerivedStateFromProps()`
   - `render()`
   - `componentDidMount()`

2. **Updating**:
   - `static getDerivedStateFromProps()`
   - `shouldComponentUpdate()`
   - `render()`
   - `getSnapshotBeforeUpdate()`
   - `componentDidUpdate()`

3. **Unmounting**:
   - `componentWillUnmount()`

4. **Error Handling**:
   - `static getDerivedStateFromError()`
   - `componentDidCatch()`

### 35. What is the significance of keys in lists?
Keys help React identify which items have changed, been added, or removed. They should be stable, predictable, and unique among siblings.

```jsx
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}
```

### 36. How to lift state up?
Lifting state up means moving shared state to the closest common ancestor:
```jsx
function Parent() {
  const [value, setValue] = useState('');
  
  return (
    <div>
      <ChildA value={value} onChange={setValue} />
      <ChildB value={value} />
    </div>
  );
}
```

### 37. What are controlled vs uncontrolled components?
- **Controlled**: Form data handled by React state
  ```jsx
  <input value={value} onChange={handleChange} />
  ```
- **Uncontrolled**: Form data handled by DOM
  ```jsx
  <input ref={inputRef} defaultValue="hello" />
  ```

### 38. How to handle side effects in components?
Use `useEffect` Hook for side effects:
```jsx
useEffect(() => {
  // Side effect code
  const subscription = props.source.subscribe();
  
  // Cleanup function
  return () => {
    subscription.unsubscribe();
  };
}, [props.source]); // Dependency array
```

### 39. What is the context API and when to use it?
Context provides a way to pass data through the component tree without prop drilling. Use it for global data like themes, authentication, etc.

```jsx
const ThemeContext = React.createContext('light');

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div className={theme}>Current theme: {theme}</div>;
}
```

### 40. How to optimize component rendering?
- Use `React.memo()` for functional components
- Use `PureComponent` for class components
- Implement `shouldComponentUpdate()`
- Use the `useMemo` and `useCallback` Hooks

---

## Hooks

### 41. What are React Hooks?
Hooks are functions that let you use state and other React features in functional components. They were introduced in React 16.8.

### 42. Explain the useState Hook
`useState` adds state to functional components:
```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

### 43. Explain the useEffect Hook
`useEffect` handles side effects in functional components:
```jsx
function DataFetcher({ userId }) {
  const [data, setData] = useState(null);
  
  useEffect(() => {
    fetchData(userId).then(setData);
  }, [userId]); // Only re-run if userId changes
  
  return <div>{data ? data.name : 'Loading...'}</div>;
}
```

### 44. What are the rules of Hooks?
1. Only call Hooks at the top level (not in loops, conditions, or nested functions)
2. Only call Hooks from React function components or custom Hooks

### 45. How to create custom Hooks?
Custom Hooks are JavaScript functions whose name starts with "use" and that may call other Hooks:
```jsx
function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });
  
  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);
  
  return [value, setValue];
}
```

### 46. Explain the useContext Hook
`useContext` accepts a context object and returns the current context value:
```jsx
const ThemeContext = React.createContext('light');

function ThemedButton() {
  const theme = useContext(ThemeContext);
  return <button className={theme}>Click me</button>;
}
```

### 47. Explain the useReducer Hook
`useReducer` is an alternative to `useState` for complex state logic:
```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    default:
      throw new Error();
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  
  return (
    <>
      Count: {state.count}
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
    </>
  );
}
```

### 48. Explain the useCallback Hook
`useCallback` returns a memoized callback function:
```jsx
function Parent({ userId }) {
  const handleClick = useCallback(() => {
    // Do something with userId
  }, [userId]); // Only recreate if userId changes
  
  return <Child onClick={handleClick} />;
}
```

### 49. Explain the useMemo Hook
`useMemo` returns a memoized value:
```jsx
function ExpensiveComponent({ a, b }) {
  const result = useMemo(() => {
    return expensiveCalculation(a, b);
  }, [a, b]); // Only recalculate when a or b changes
  
  return <div>{result}</div>;
}
```

### 50. Explain the useRef Hook
`useRef` returns a mutable ref object whose `.current` property is initialized to the passed argument:
```jsx
function TextInput() {
  const inputRef = useRef(null);
  
  const focusInput = () => {
    inputRef.current.focus();
  };
  
  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>Focus</button>
    </>
  );
}
```

### 51. Explain the useImperativeHandle Hook
`useImperativeHandle` customizes the instance value that is exposed when using `ref`:
```jsx
function FancyInput(props, ref) {
  const inputRef = useRef();
  
  useImperativeHandle(ref, () => ({
    focus: () => {
      inputRef.current.focus();
    },
    // Other methods
  }));
  
  return <input ref={inputRef} />;
}

FancyInput = forwardRef(FancyInput);
```

### 52. Explain the useLayoutEffect Hook
`useLayoutEffect` has the same signature as `useEffect`, but it fires synchronously after all DOM mutations:
```jsx
function Tooltip() {
  const ref = useRef();
  
  useLayoutEffect(() => {
    const { height } = ref.current.getBoundingClientRect();
    // Adjust position based on height
  });
  
  return <div ref={ref}>Tooltip content</div>;
}
```

### 53. How to test components that use Hooks?
Use React Testing Library to test components with Hooks:
```jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Counter from './Counter';

test('increments counter', () => {
  render(<Counter />);
  const button = screen.getByText('Click me');
  fireEvent.click(button);
  expect(screen.getByText('You clicked 1 times')).toBeInTheDocument();
});
```

### 54. What are the limitations of Hooks?
- Hooks can't be called conditionally or in loops
- Hooks only work in functional components
- Some patterns from class components don't translate directly

### 55. How to replace lifecycle methods with Hooks?
| Class Lifecycle | Hook Equivalent |
|-----------------|-----------------|
| componentDidMount | useEffect with empty dependency array |
| componentDidUpdate | useEffect with dependencies |
| componentWillUnmount | Return function from useEffect |
| shouldComponentUpdate | React.memo, useMemo |

---

## Performance Optimization

### 56. How to optimize React application performance?
- Use React.memo for component memoization
- Implement shouldComponentUpdate in class components
- Use useMemo and useCallback Hooks
- Code splitting with React.lazy and Suspense
- Virtualize long lists with react-window
- Avoid unnecessary re-renders

### 57. What is React.memo and when to use it?
`React.memo` is a higher-order component that memoizes functional components:
```jsx
const MyComponent = React.memo(function MyComponent(props) {
  // Only re-renders if props change
  return <div>{props.value}</div>;
});
```

### 58. How does useCallback help with performance?
`useCallback` returns a memoized callback, preventing unnecessary re-renders of child components:
```jsx
function Parent() {
  const [count, setCount] = useState(0);
  
  const increment = useCallback(() => {
    setCount(c => c + 1);
  }, []); // Never changes
  
  return <Child onIncrement={increment} />;
}
```

### 59. How does useMemo help with performance?
`useMemo` memoizes expensive calculations:
```jsx
function ExpensiveComponent({ a, b }) {
  const result = useMemo(() => expensiveCalculation(a, b), [a, b]);
  
  return <div>{result}</div>;
}
```

### 60. What is code splitting and how to implement it?
Code splitting divides your bundle into smaller chunks that load on demand. Implement with `React.lazy` and `Suspense`:
```jsx
const LazyComponent = React.lazy(() => import('./LazyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </Suspense>
  );
}
```

### 61. How to virtualize long lists?
Use libraries like `react-window` to render only visible items:
```jsx
import { FixedSizeList as List } from 'react-window';

function MyList({ items }) {
  return (
    <List
      height={400}
      itemCount={items.length}
      itemSize={35}
    >
      {({ index, style }) => (
        <div style={style}>{items[index]}</div>
      )}
    </List>
  );
}
```

### 62. How to identify performance bottlenecks?
- Use React DevTools Profiler
- Browser performance tools
- Console.time and console.timeEnd
- React's production build for accurate measurements

### 63. What is the significance of the key prop in performance?
Proper keys help React identify elements efficiently during reconciliation, minimizing DOM operations and improving performance.

### 64. How to avoid common performance pitfalls?
- Avoid inline function definitions in render
- Avoid inline object literals in render
- Use appropriate memoization techniques
- Implement proper list virtualization

### 65. What is windowing and why is it important?
Windowing (or virtualization) renders only the visible portion of a large list, significantly improving performance for long lists.

---

## Routing

### 66. What is React Router and how does it work?
React Router is the standard routing library for React. It enables navigation between views of different components:
```jsx
import { BrowserRouter, Route, Switch } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Switch>
        <Route exact path="/" component={Home} />
        <Route path="/about" component={About} />
        <Route path="/users/:id" component={User} />
      </Switch>
    </BrowserRouter>
  );
}
```

### 67. How to handle programmatic navigation?
Use the `useHistory` Hook for programmatic navigation:
```jsx
import { useHistory } from 'react-router-dom';

function LoginButton() {
  const history = useHistory();
  
  const handleLogin = () => {
    // Perform login
    history.push('/dashboard');
  };
  
  return <button onClick={handleLogin}>Login</button>;
}
```

### 68. How to pass data between routes?
1. **URL Parameters**: 
   ```jsx
   <Route path="/users/:userId" component={User} />
   // Access with useParams Hook
   ```

2. **Query Parameters**:
   ```jsx
   history.push('/users?filter=active');
   // Access with useLocation Hook
   ```

3. **State**:
   ```jsx
   history.push('/user', { user: userData });
   // Access with location.state
   ```

### 69. How to implement protected routes?
Create a wrapper component that checks authentication:
```jsx
function ProtectedRoute({ component: Component, ...rest }) {
  const { user } = useAuth();
  
  return (
    <Route
      {...rest}
      render={(props) =>
        user ? <Component {...props} /> : <Redirect to="/login" />
      }
    />
  );
}
```

### 70. How to handle 404 pages?
Add a catch-all route at the end of your Switch:
```jsx
<Switch>
  <Route exact path="/" component={Home} />
  <Route path="/about" component={About} />
  <Route component={NotFound} />
</Switch>
```

---

## State Management (Redux Toolkit)

### 71. What is Redux Toolkit and why is it preferred over plain Redux?
Redux Toolkit (RTK) is the official, opinionated, batteries-included toolset for efficient Redux development. It's preferred because:
- Reduces boilerplate code significantly
- Provides better defaults and best practices out of the box
- Includes utilities like `createSlice`, `createAsyncThunk`
- Has built-in support for Immer for immutable updates
- Includes Redux DevTools Extension setup by default

### 72. How do you create a store with Redux Toolkit?
```jsx
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
});

// In main.jsx (Vite)
import { store } from './app/store';
import { Provider } from 'react-redux';

ReactDOM.createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

### 73. What is createSlice and how do you use it?
`createSlice` automatically generates action creators and action types based on reducer functions:
```jsx
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: 0,
  reducers: {
    increment: (state) => state + 1,
    decrement: (state) => state - 1,
    incrementByAmount: (state, action) => state + action.payload,
  },
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

### 74. How do you handle async actions with createAsyncThunk?
```jsx
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';

export const fetchUserById = createAsyncThunk(
  'users/fetchById',
  async (userId, thunkAPI) => {
    const response = await fetch(`/api/users/${userId}`);
    return await response.json();
  }
);

const usersSlice = createSlice({
  name: 'users',
  initialState: { entities: [], loading: 'idle' },
  reducers: {},
  extraReducers: (builder) => {
    builder
      .addCase(fetchUserById.pending, (state) => {
        state.loading = 'pending';
      })
      .addCase(fetchUserById.fulfilled, (state, action) => {
        state.loading = 'idle';
        state.entities.push(action.payload);
      })
      .addCase(fetchUserById.rejected, (state) => {
        state.loading = 'idle';
      });
  },
});
```

### 75. How do you use RTK Query for data fetching?
RTK Query is included in Redux Toolkit for data fetching:
```jsx
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const apiSlice = createApi({
  reducerPath: 'api',
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => '/users',
    }),
    getUser: builder.query({
      query: (id) => `/users/${id}`,
    }),
  }),
});

export const { useGetUsersQuery, useGetUserQuery } = apiSlice;
```

### 76. How do you connect components to Redux Toolkit store?
Using React-Redux hooks:
```jsx
import { useSelector, useDispatch } from 'react-redux';
import { increment } from './counterSlice';

function Counter() {
  const count = useSelector((state) => state.counter);
  const dispatch = useDispatch();

  return (
    <div>
      <span>{count}</span>
      <button onClick={() => dispatch(increment())}>Increment</button>
    </div>
  );
}
```

### 77. What are the advantages of using Immer in Redux Toolkit?
Immer allows you to write "mutative" logic that becomes immutable updates:
```jsx
const todosSlice = createSlice({
  name: 'todos',
  initialState: [],
  reducers: {
    addTodo: (state, action) => {
      // This looks like mutation but creates new state
      state.push(action.payload);
    },
    toggleTodo: (state, action) => {
      const todo = state.find(todo => todo.id === action.payload);
      if (todo) {
        todo.completed = !todo.completed;
      }
    },
  },
});
```

### 78. How do you handle side effects with Redux Toolkit?
Using `createAsyncThunk` for async logic or middleware like `redux-saga`/`redux-observable` for complex scenarios:
```jsx
export const fetchPosts = createAsyncThunk(
  'posts/fetchPosts',
  async (_, { rejectWithValue }) => {
    try {
      const response = await fetch('/api/posts');
      return await response.json();
    } catch (error) {
      return rejectWithValue(error.message);
    }
  }
);
```

### 79. How do you set up Redux DevTools with Redux Toolkit?
Redux DevTools are configured automatically by `configureStore`:
```jsx
const store = configureStore({
  reducer: {
    // your reducers
  },
  devTools: process.env.NODE_ENV !== 'production', // Enabled in development
});
```

### 80. What are alternatives to Redux Toolkit?
- **Zustand**: Minimalist state management
- **Jotai**: Atomic state management
- **Recoil**: State management by Facebook
- **Context API**: Built-in React solution
- **React Query/SWR**: Server state management

---

## Vite & Modern Tooling

### 81. What is Vite and why is it better than Create React App?
Vite is a build tool that provides:
- Faster cold starts and hot module replacement (HMR)
- Native ES modules during development
- Optimized build process with Rollup
- Better developer experience
- Smaller bundle sizes
- Out-of-the-box TypeScript support

### 82. How do you create a React app with Vite?
```bash
npm create vite@latest my-react-app -- --template react
# or
yarn create vite my-react-app --template react
# or
pnpm create vite my-react-app --template react

cd my-react-app
npm install
npm run dev
```

### 83. What's the project structure of a Vite React app?
```
my-react-app/
├── public/
│   └── vite.svg
├── src/
│   ├── assets/
│   ├── components/
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── vite.config.js
├── package.json
└── eslint.config.js
```

### 84. How do you configure environment variables in Vite?
Vite uses `.env` files with `VITE_` prefix:
```env
VITE_API_URL=https://api.example.com
VITE_APP_TITLE=My Vite App
```
```jsx
const apiUrl = import.meta.env.VITE_API_URL;
const appTitle = import.meta.env.VITE_APP_TITLE;
```

### 85. How do you add plugins to Vite?
In `vite.config.js`:
```jsx
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import eslint from 'vite-plugin-eslint';

export default defineConfig({
  plugins: [
    react(),
    eslint(),
  ],
  server: {
    port: 3000,
    open: true,
  },
});
```

### 86. How do you handle routing in a Vite React app?
Install and use React Router:
```bash
npm install react-router-dom
```
```jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
}
```

### 87. How do you set up testing in a Vite React app?
Vite works with Vitest (recommended) or Jest:
```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom
```
```jsx
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: 'jsdom',
    setupFiles: './src/test/setup.js',
  },
});
```

### 88. How do you optimize production builds with Vite?
Vite automatically optimizes builds, but you can customize:
```jsx
// vite.config.js
export default defineConfig({
  build: {
    minify: 'esbuild',
    sourcemap: false,
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
        },
      },
    },
  },
});
```

### 89. How do you deploy a Vite React app?
Vite apps can be deployed to various platforms:
```bash
# Build the app
npm run build

# The built files are in the 'dist' directory
# Deploy to Netlify, Vercel, GitHub Pages, etc.
```

### 90. What are the main differences between Vite and Create React App?
| Feature | Vite | Create React App |
|---------|------|------------------|
| Dev Server | Native ESM, faster | Webpack dev server |
| HMR | Faster, preserve state | Standard HMR |
| Build Tool | Rollup | Webpack |
| Configuration | Less config needed | More configuration |
| TypeScript | Native support | Requires config |
| Bundle Size | Smaller | Larger |

---

## Testing with Vitest

### 91. How do you set up Vitest with Vite React app?
```bash
npm install -D vitest jsdom @testing-library/react @testing-library/jest-dom @testing-library/user-event
```
```jsx
// vitest.config.js
import { defineConfig } from 'vitest/config';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [react()],
  test: {
    environment: 'jsdom',
    globals: true,
    setupFiles: './src/test/setup.js',
  },
});
```
```jsx
// src/test/setup.js
import { expect, afterEach } from 'vitest';
import { cleanup } from '@testing-library/react';
import * as matchers from '@testing-library/jest-dom/matchers';

expect.extend(matchers);
afterEach(cleanup);
```

### 92. How do you test components with Vitest?
```jsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import Button from './Button';

describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByText('Click me')).toBeInTheDocument();
  });

  it('calls onClick when clicked', () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click me</Button>);
    
    fireEvent.click(screen.getByText('Click me'));
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
```

### 93. How do you mock API calls in Vitest?
```jsx
import { vi } from 'vitest';

// Mock a module
vi.mock('../api', () => ({
  fetchUser: vi.fn(() => Promise.resolve({ name: 'John' })),
}));

// Mock fetch globally
global.fetch = vi.fn(() =>
  Promise.resolve({
    json: () => Promise.resolve({ data: 'test' }),
  })
);
```

### 94. How do you test async components with Vitest?
```jsx
import { render, screen, waitFor } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import AsyncComponent from './AsyncComponent';

describe('AsyncComponent', () => {
  it('loads and displays data', async () => {
    vi.spyOn(global, 'fetch').mockResolvedValue({
      json: () => Promise.resolve({ data: 'test data' }),
    });

    render(<AsyncComponent />);
    
    await waitFor(() => {
      expect(screen.getByText('test data')).toBeInTheDocument();
    });
  });
});
```

### 95. How do you test Redux Toolkit slices with Vitest?
```jsx
import { describe, it, expect } from 'vitest';
import counterReducer, { increment, decrement } from './counterSlice';

describe('counter slice', () => {
  it('should handle initial state', () => {
    expect(counterReducer(undefined, { type: 'unknown' })).toEqual(0);
  });

  it('should handle increment', () => {
    const actual = counterReducer(2, increment());
    expect(actual).toEqual(3);
  });

  it('should handle decrement', () => {
    const actual = counterReducer(5, decrement());
    expect(actual).toEqual(4);
  });
});
```

### 96. How do you test components with React Router in Vitest?
```jsx
import { render, screen } from '@testing-library/react';
import { BrowserRouter } from 'react-router-dom';
import { describe, it, expect } from 'vitest';
import Navigation from './Navigation';

describe('Navigation', () => {
  it('renders navigation links', () => {
    render(
      <BrowserRouter>
        <Navigation />
      </BrowserRouter>
    );
    
    expect(screen.getByText('Home')).toBeInTheDocument();
    expect(screen.getByText('About')).toBeInTheDocument();
  });
});
```

### 97. How do you test components with Context in Vitest?
```jsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { ThemeProvider } from './ThemeContext';
import ThemedComponent from './ThemedComponent';

describe('ThemedComponent', () => {
  it('uses theme from context', () => {
    render(
      <ThemeProvider value="dark">
        <ThemedComponent />
      </ThemeProvider>
    );
    
    expect(screen.getByText('Current theme: dark')).toBeInTheDocument();
  });
});
```

### 98. How do you test custom Hooks with Vitest?
```jsx
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import useCounter from './useCounter';

describe('useCounter', () => {
  it('should increment counter', () => {
    const { result } = renderHook(() => useCounter());
    
    act(() => {
      result.current.increment();
    });
    
    expect(result.current.count).toBe(1);
  });
});
```

### 99. How do you test error boundaries with Vitest?
```jsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import ErrorBoundary from './ErrorBoundary';
import ErrorComponent from './ErrorComponent';

describe('ErrorBoundary', () => {
  it('catches errors and displays fallback', () => {
    // Suppress console error for this test
    vi.spyOn(console, 'error').mockImplementation(() => {});
    
    render(
      <ErrorBoundary fallback={<div>Error occurred</div>}>
        <ErrorComponent />
      </ErrorBoundary>
    );
    
    expect(screen.getByText('Error occurred')).toBeInTheDocument();
  });
});
```

### 100. How do you generate code coverage reports with Vitest?
```jsx
// vitest.config.js
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    coverage: {
      provider: 'v8', // or 'istanbul'
      reporter: ['text', 'json', 'html'],
    },
  },
});
```
Run tests with coverage:
```bash
npm test -- --coverage
```

---

## Advanced Patterns

### 101. What are render props?
Render props is a pattern where a component receives a function as a prop that returns React elements:
```jsx
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  
  const handleMouseMove = (e) => {
    setPosition({ x: e.clientX, y: e.clientY });
  };
  
  return (
    <div onMouseMove={handleMouseMove}>
      {render(position)}
    </div>
  );
}

// Usage
<MouseTracker render={({ x, y }) => (
  <h1>The mouse position is ({x}, {y})</h1>
)} />
```

### 102. What is the compound components pattern?
Compound components are components that work together as a group:
```jsx
function Tabs({ children }) {
  const [activeIndex, setActiveIndex] = useState(0);
  
  return React.Children.map(children, (child, index) =>
    React.cloneElement(child, {
      isActive: index === activeIndex,
      onSelect: () => setActiveIndex(index)
    })
  );
}

function Tab({ isActive, onSelect, children }) {
  return (
    <button onClick={onSelect} className={isActive ? 'active' : ''}>
      {children}
    </button>
  );
}

// Usage
<Tabs>
  <Tab>First</Tab>
  <Tab>Second</Tab>
  <Tab>Third</Tab>
</Tabs>
```

### 103. What is the provider pattern?
The provider pattern uses React Context to provide data to components deep in the tree:
```jsx
const ThemeContext = React.createContext();

function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  const value = {
    theme,
    toggleTheme: () => setTheme(theme === 'light' ? 'dark' : 'light')
  };
  
  return (
    <ThemeContext.Provider value={value}>
      {children}
    </ThemeContext.Provider>
  );
}

function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within a ThemeProvider');
  }
  return context;
}
```

### 104. What are error boundaries?
Error boundaries are React components that catch JavaScript errors anywhere in their child component tree:
```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }
  
  static getDerivedStateFromError(error) {
    return { hasError: true };
  }
  
  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error, errorInfo);
  }
  
  render() {
    if (this.state.hasError) {
      return this.props.fallback || <h1>Something went wrong.</h1>;
    }
    
    return this.props.children;
  }
}

// Usage
<ErrorBoundary fallback={<div>Error!</div>}>
  <MyComponent />
</ErrorBoundary>
```

### 105. How to implement code splitting?
Use `React.lazy` and `Suspense` for code splitting:
```jsx
const LazyComponent = React.lazy(() => import('./LazyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </Suspense>
  );
}
```

### 106. What are portals and when to use them?
Portals let you render children into a DOM node that exists outside the DOM hierarchy of the parent component. Useful for modals, tooltips, etc.

```jsx
function Modal({ children }) {
  return ReactDOM.createPortal(
    children,
    document.getElementById('modal-root')
  );
}
```

### 107. How to handle accessibility in React?
- Use semantic HTML elements
- Add ARIA attributes when needed
- Manage focus properly
- Support keyboard navigation
- Test with screen readers

### 108. What is server-side rendering (SSR) and how to implement it?
SSR renders React components on the server and sends HTML to the client. Implement with frameworks like Next.js or custom setups with `ReactDOMServer`:
```jsx
import { renderToString } from 'react-dom/server';

const html = renderToString(<App />);
```

### 109. What is static site generation (SSG)?
SSG pre-renders pages at build time. Next.js supports SSG with `getStaticProps`:
```jsx
export async function getStaticProps() {
  const data = await fetchData();
  return {
    props: { data }
  };
}

function Page({ data }) {
  return <div>{data}</div>;
}
```

### 110. How to implement internationalization (i18n)?
Use libraries like `react-i18next`:
```jsx
import { useTranslation } from 'react-i18next';

function MyComponent() {
  const { t, i18n } = useTranslation();
  
  return (
    <div>
      <h1>{t('welcome')}</h1>
      <button onClick={() => i18n.changeLanguage('de')}>
        Deutsch
      </button>
    </div>
  );
}
```

---

## Security

### 111. How to prevent XSS attacks in React?
- Use JSX escaping (automatic)
- Avoid `dangerouslySetInnerHTML` when possible
- Sanitize user input with libraries like DOMPurify
- Validate and sanitize data from external sources

### 112. How to safely use dangerouslySetInnerHTML?
Always sanitize HTML before using `dangerouslySetInnerHTML`:
```jsx
import DOMPurify from 'dompurify';

function MyComponent({ htmlContent }) {
  const cleanHtml = DOMPurify.sanitize(htmlContent);
  
  return <div dangerouslySetInnerHTML={{ __html: cleanHtml }} />;
}
```

### 113. How to secure API calls?
- Use HTTPS for all API calls
- Implement proper authentication (JWT, OAuth)
- Validate and sanitize API responses
- Use CORS properly
- Implement rate limiting on the server

### 114. How to handle authentication securely?
- Store tokens in HTTP-only cookies
- Use secure and same-site cookie attributes
- Implement token refresh mechanisms
- Use context or state management for auth state
- Protect routes on both client and server

### 115. How to prevent CSRF attacks?
- Use anti-CSRF tokens
- Implement same-site cookie attributes
- Validate request origins
- Use frameworks with built-in CSRF protection

### 116. How to secure sensitive data in React apps?
- Never store secrets in client-side code
- Use environment variables for configuration
- Implement proper access controls
- Use encryption for sensitive data

### 117. How to implement content security policy (CSP)?
Configure CSP headers on your server:
```
Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline';
```

### 118. How to prevent JSON hijacking?
- Prefix JSON responses with `)]}',\n`
- Use proper Content-Type headers
- Implement CSRF protection

### 119. How to handle file uploads securely?
- Validate file types and sizes on client and server
- Scan files for malware
- Store files securely with proper access controls
- Use signed URLs for direct uploads to cloud storage

### 120. How to implement secure communication between components?
- Validate all data passed through props and context
- Use TypeScript for type safety
- Implement proper error boundaries
- Sanitize data from third-party libraries

---

## Architecture & Best Practices

### 121. How to structure a React application?
Common patterns:
```
src/
  components/     # Reusable UI components
  containers/     # Connected components (if using Redux)
  pages/          # Page-level components
  hooks/          # Custom hooks
  utils/          # Utility functions
  services/       # API calls and external services
  store/          # Redux store (if using Redux)
  styles/         # Global styles and themes
  assets/         # Images, fonts, etc.
```

### 122. What are component design patterns?
- Presentational vs Container components
- Compound components
- Higher-order components
- Render props
- Custom hooks

### 123. How to manage application state?
- Local state (useState)
- Lifted state (shared between components)
- Context API (global state)
- State management libraries (Redux Toolkit, etc.)

### 124. How to handle side effects?
- useEffect Hook
- Custom hooks
- Redux middleware (thunk, saga, etc.)
- React Query or SWR for data fetching

### 125. How to optimize bundle size?
- Code splitting with React.lazy
- Tree shaking
- Bundle analysis with webpack-bundle-analyzer
- Compression and minification
- Externalizing dependencies

### 126. How to implement error handling?
- Error boundaries for UI errors
- Try/catch for JavaScript errors
- Proper API error handling
- Global error reporting (Sentry, etc.)

### 127. How to implement logging and monitoring?
- Console logging in development
- Service like Sentry for error tracking
- Analytics for user behavior
- Performance monitoring

### 128. How to handle configuration?
- Environment variables
- Configuration files
- Feature flags
- Runtime configuration

### 129. How to implement internationalization?
- Libraries like react-i18next
- Content management systems
- Translation workflows
- RTL (right-to-left) support

### 130. What are React best practices?
- Use functional components and hooks
- Keep components small and focused
- Use proper key props in lists
- Avoid unnecessary re-renders
- Use TypeScript for type safety
- Write tests for critical functionality
- Follow accessibility guidelines
- Use semantic HTML
- Implement proper error handling
- Optimize performance

---
