# Prompts.md

### 1. Understanding Redux Toolkit
I am new to Redux Toolkit. Explain Redux, Store, Slice, Action, Dispatch, and Selector in simple terms using my Cine-Stream movie app as the example. Also explain why Redux is useful compared to Context API.

### 2. Setting Up Favorites with Redux 
Help me move the existing Favorites logic from Context API to Redux Toolkit. Keep the current behavior the same and explain which files need to change and why.

### 3. Understanding Redux State Flow
Explain the data flow when I click the Favorite button in Cine-Stream. Show how the component, dispatch, Redux slice, store, selector, and LocalStorage work together.

### 4. Adding Global Filters
I want Category and Price Range filters to be controlled globally with Redux. Help me implement this without breaking the existing movie search and infinite scrolling.

### 5. Understanding Performance Optimization
Explain useMemo, useCallback, and React.memo in simple terms. Then identify small places in my Cine-Stream app where they would actually be useful instead of adding unnecessary optimization.

### 6. Adding a Global Theme
Help me add a light/dark theme using Redux Toolkit. I want the theme to work across the whole app, persist after refresh using LocalStorage, and avoid Next.js SSR hydration issues. Keep the implementation simple and explain the important parts.