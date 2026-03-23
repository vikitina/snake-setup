# 1. Setup project
### using npm
npm create vite@latest my-react-app -- --template react-ts

### setup absolute paths
```
npm install -D @types/node path
```

#### vite.config.ts:

```
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import path from 'path'

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
})
```


#### vite.config.ts
```
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

#### tsconfig.app.json
```
"baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
}
```

### Structure
src/
 ├── components/
 │    ├── GameBoard.jsx
 │    ├── Snake.jsx
 │    ├── Food.jsx
 │    └── Score.jsx
 │
 ├── game/
 │    ├── gameEngine.js
 │    ├── snake.js
 │    ├── food.js
 │    ├── collision.js
 │    └── constants.js
 │
 ├── hooks/
 │    └── useGameLoop.js
 │
 ├── utils/
 │    └── randomPosition.js
 │
 └── App.jsx



