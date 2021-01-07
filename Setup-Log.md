# Documentation for the setup process

## Next.js with Typescript
2021-01-07
```sh
npx create-react-app gitcms
touch tsconfig.js
npm i -D typescript @types/react @types/node
mkdir ./src
tsconfig.json: add baseUrl: './src'
mv styles src/
mv pages src/
rm src/styles/*
src/pages/_app.js > _app.tsx
src/pages/index.js > index.tsx
remove all content create empty functional component with react snippet: rafce IndexPage
git init
adding types to index.tsx and _app.tsx
```

tsconfig.json
```json
{
  "compilerOptions": {
    "baseUrl": "./src",
    "target": "es5",
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": false,
    "forceConsistentCasingInFileNames": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve"
  },
  "exclude": ["node_modules"],
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx"]
}
```

## Eslint, Prettier
2021-01-07
```sh
npm i -D 
    "@types/webpack-env": "^1.16.0",
    "@typescript-eslint/eslint-plugin": "^4.12.0",
    "@typescript-eslint/parser": "^4.12.0",
    "eslint": "^7.17.0",
    "eslint-config-prettier": "^7.1.0",
    "eslint-plugin-prettier": "^3.3.1",
    "eslint-plugin-react": "^7.22.0",
    "eslint-plugin-react-hooks": "^4.2.0",
    "husky": "^4.3.7",
    "lint-staged": "^10.5.3",
    "prettier": "^2.2.1",
    "pretty-quick": "^3.1.0",
    "typescript": "^4.1.3"
```

package.json
```json
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "eslint --ext .ts,.tsx",
    "lint:fix": "eslint --ext .ts,.tsx --fix"
  },
  "husky": {
    "hooks": {
      "pre-commit": "pretty-quick --staged && npm run lint"
    }
  },
````

.prettierrc
```json
{
  "semi": true,
  "singleQuote": true
}
```

.eslintrc.json
```json
{
  "parser": "@typescript-eslint/parser",
  "extends": [
    "plugin:@typescript-eslint/recommended",
    "plugin:react/recommended",
    "plugin:prettier/recommended"
  ],
  "plugins": ["@typescript-eslint", "react", "react-hooks", "prettier"],
  "rules": {
    "react/react-in-jsx-scope": "off",
    "@typescript-eslint/no-explicit-any": "off",
    "react/prop-types": "off",
    "react-hooks/rules-of-hooks": "warn",
    "react-hooks/exhaustive-deps": "warn"
  },
  "globals": {
    "React": "writable"
  }
}
```

## PostCSS Autoprefixer
2021-01-07
```sh
npm i -D
    "postcss": "^8.2.3",
    "autoprefixer": "^10.2.0",
```

package.json
```json
  "browserslist": [
    "> 1%"
  ],
```

## TailwindCSS
2021-07-01

