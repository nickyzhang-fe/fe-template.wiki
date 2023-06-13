### eslint-plugin-vue
`eslint` 官方支持的 `Vue` 插件，详情请戳[这里](https://eslint.vuejs.org/)  
本次使用 `eslint-plugin-vue`，需要使用 `eslint` 依赖

```
npm install eslint eslint-plugin-vue -D
```

### `standard` 规范

如果使用 `standard` 规范需要安装以下依赖

```
npm install eslint-config-standard eslint-plugin-promise eslint-plugin-import eslint-plugin-node -D
```

> `@vue/eslint-config-standard` 是 `eslint-config-standard` 的集成，可以使用 `@vue/eslint-config-standard` 替换 `eslint-config-standard`

### vite-plugin-eslint
用于配置 `vite` 运行的时候自动检测 `eslint` 规范

```
npm install vite-plugin-eslint -D
```

### `TypeScript` 支持

如果需要支持 `TypeScript` 需要安装 `@typescript-eslint/eslint-plugin`

```
npm install @typescript-eslint/eslint-plugin @vue/eslint-config-typescript -D
```
同时需要安装相应的 `TypeScript` 解析器

```
npm install @typescript-eslint/parser -D
```

### prettier

```
npm install prettier eslint-plugin-prettier @vue/eslint-config-prettier -D
```

`@vue/eslint-config-prettier` 是对 `@vue/eslint-config-prettier` 的集成，安装任意一个即可

使用 `eslint-config-prettier` 来解决 `prettier` 和 `eslint` 冲突问题，将部门 `eslint` 规则禁用了，使用 `eslint-plugin-prettier` 将 `prettier` 作为 `ESLint` 的规则来使用，同时可通过 `eslint --fix` 来修复。

### 配置文件

在根目录创建 `.eslintrc.js` 文件，内容如下：

```javascript
module.exports = {
  root: true,
  parserOptions: {
    ecmaVersion: 7,
    parser: '@typescript-eslint/parser', // 配置TypeScript解析器
    ecmaFeatures: {
      jsx: true,
      modules: true,
    },
  },
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/eslint-recommended', // typescript推荐规则
    'plugin:vue/vue3-recommended', // eslint-plugin-vue 推荐规则
    'plugin:prettier/recommended',
  ],
  plugins: ['vue'] // 代表使用的 eslint-plugin-vue插件
}
```

### 配置 `eslint`

在 `vscode` 的 `setting.json` 中配置
```javascript
"editor.formatOnSave": true, // 文件自动保存
"editor.codeActionsOnSave": {  Automatically fix eslint when saved
    "source.fixAll": true,
},
```