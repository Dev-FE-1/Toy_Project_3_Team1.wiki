## ESLint
- JavaScript 코드의 일관성과 버그를 방지하기 위해 ESLint를 사용.


```

module.exports = {
  env: {
    browser: true,
    es2021: true,
  },
  extends: [
    'eslint:recommended',
    'plugin:react/recommended',
    'prettier',
    'plugin:prettier/recommended',
  ],
  parserOptions: {
    ecmaFeatures: {
      jsx: true,
    },
    ecmaVersion: 12,
    sourceType: 'module',
  },
  plugins: [
    'react',
    'prettier',
  ],
  rules: {
    'prettier/prettier': 'error',
    'react/react-in-jsx-scope': 'off',
    'react/prop-types': 'off',
    'no-console': 'warn',
    'no-unused-vars': 'warn',
  },
};

```

## Prettier
- 코드를 자동으로 포맷팅하여 일관된 스타일을 유지.
- 작성한 코드의 가독성을 향상시키고, 팀 내에서 스타일 논쟁을 줄여 개발자가 로직에 더 집중할 수 있도록 함.

```
{
  "printWidth": 100,
  "tabWidth": 2,  
  "singleQuote": true,
  "bracketSpacing": true,
  "semi": false,
  "trailingComma": "es5",
  "arrowParens": "always",
}
```

