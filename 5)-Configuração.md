# 🛠️ Visão Geral das Configurações

O StreamVibe utiliza um conjunto abrangente de ferramentas e configurações para garantir desenvolvimento eficiente, qualidade de código e deploy otimizado. Todas as configurações seguem as melhores práticas da comunidade React/TypeScript.

## 📦 Package.json

### 📋 Informações do Projeto

```json
{
  "name": "reactt",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "license": "BSD-2-Clause"
}
```

### 🚀 Scripts Disponíveis

```json
{
  "scripts": {
    "i18n:extract": "node scripts/i18n-extract.js",
    "dev": "vite",
    "build": "tsc -b && vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  }
}
```

**Descrição dos Scripts**:
- `dev` - Inicia servidor de desenvolvimento
- `build` - Compila TypeScript e gera build de produção
- `lint` - Executa verificação de código com ESLint
- `preview` - Visualiza build de produção localmente
- `i18n:extract` - Extrai strings para tradução

### 📚 Dependências Principais

#### 🎭 React Ecosystem
```json
{
  "react": "^19.1.0",
  "react-dom": "^19.1.0",
  "react-router-dom": "^7.6.2",
  "react-icons": "^5.5.0"
}
```

#### 🎨 UI & Styling
```json
{
  "tailwindcss": "^4.1.10",
  "@tailwindcss/vite": "^4.1.10",
  "motion": "^12.18.1"
}
```

#### 🌍 Internacionalização
```json
{
  "i18next": "^25.4.0",
  "react-i18next": "^15.7.0",
  "i18next-scanner": "^4.6.0"
}
```

#### 🔧 Build Tools
```json
{
  "@vitejs/plugin-react": "^4.6.0",
  "vite": "^6.3.5"
}
```

### 🛠️ DevDependencies

#### 🔍 Linting & Formatting
```json
{
  "eslint": "^9.25.0",
  "@eslint/js": "^9.25.0",
  "typescript-eslint": "^8.30.1",
  "eslint-plugin-react-hooks": "^5.2.0",
  "eslint-plugin-react-refresh": "^0.4.19"
}
```

#### 📝 TypeScript
```json
{
  "typescript": "~5.8.3",
  "@types/react": "^19.1.10",
  "@types/react-dom": "^19.1.7",
  "@types/node": "^24.0.14"
}
```

#### 🔧 Build & Development
```json
{
  "@vitejs/plugin-react-swc": "^3.9.0",
  "@modyfi/vite-plugin-yaml": "^1.1.1",
  "i18next-parser": "^9.3.0"
}
```

## ⚙️ TypeScript Configuration

### 🎯 Configuração Principal (`tsconfig.json`)

```json
{
  "files": [],
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@app/*": ["src/app/*"],
      "@i18n/*": ["src/i18n/*"],
      "@auth/*": ["src/features/auth/*"],
      "@content/*": ["src/features/Content/*"],
      "@layout/*": ["src/features/layout/*"],
      "@shared/*": ["src/shared/*"]
    }
  },
  "references": [
    { "path": "./tsconfig.app.json" },
    { "path": "./tsconfig.node.json" }
  ]
}
```

**Características**:
- **Path Mapping**: Aliases para imports limpos
- **Project References**: Configuração modular
- **Base URL**: Configuração de resolução de módulos

### 📱 App Configuration (`tsconfig.app.json`)

```json
{
  "extends": "./tsconfig.json",
  "compilerOptions": {
    "target": "ES2020",
    "useDefineForClassFields": true,
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["src"]
}
```

**Características**:
- **Target ES2020**: JavaScript moderno
- **Strict Mode**: Verificações rigorosas
- **JSX**: Suporte completo ao JSX
- **Module Resolution**: Resolução otimizada

### 🖥️ Node Configuration (`tsconfig.node.json`)

```json
{
  "compilerOptions": {
    "composite": true,
    "skipLibCheck": true,
    "module": "ESNext",
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true,
    "strict": true
  },
  "include": ["vite.config.ts"]
}
```

## ⚡ Vite Configuration

### 🚀 Configuração Principal (`vite.config.ts`)

```typescript
import react from '@vitejs/plugin-react';
import path from 'path';
import { defineConfig } from 'vite';
import tailwindcss from "@tailwindcss/vite";
import yaml from '@modyfi/vite-plugin-yaml';

export default defineConfig({
    server: {
        allowedHosts: ['ui-streamvibe.duckdns.org']
    },
    plugins: [
        yaml(),
        react(),
        tailwindcss(),
    ],
    resolve: {
        alias: {
            '@app': path.resolve(__dirname, 'src/app'),
            '@i18n': path.resolve(__dirname, 'src/i18n'),
            '@auth': path.resolve(__dirname, 'src/features/auth'),
            '@content': path.resolve(__dirname, 'src/features/Content'),
            '@layout': path.resolve(__dirname, 'src/features/layout'),
            '@shared': path.resolve(__dirname, 'src/shared'),
        },
    },
})
```

**Plugins Configurados**:
- **@vitejs/plugin-react**: Suporte ao React
- **@tailwindcss/vite**: Integração com TailwindCSS
- **@modyfi/vite-plugin-yaml**: Suporte a arquivos YAML

**Características**:
- **Hot Module Replacement**: Recarga rápida em desenvolvimento
- **Path Aliases**: Imports limpos e organizados
- **YAML Support**: Suporte a arquivos de configuração YAML
- **Allowed Hosts**: Configuração de hosts permitidos

## 🔍 ESLint Configuration

### 📋 Configuração Principal (`eslint.config.js`)

```javascript
import js from '@eslint/js';
import globals from 'globals';
import reactHooks from 'eslint-plugin-react-hooks';
import reactRefresh from 'eslint-plugin-react-refresh';
import tseslint from 'typescript-eslint';

export default tseslint.config(
    { ignores: ['dist'] },
    {
        files: ['**/*.{ts,tsx}'],
        languageOptions: {
            ecmaVersion: 2020,
            globals: globals.browser,
        },
        plugins: {
            'react-hooks': reactHooks,
            'react-refresh': reactRefresh,
        },
        rules: {
            ...reactHooks.configs.recommended.rules,
            'react-refresh/only-export-components': [
                'warn',
                { allowConstantExport: true },
            ],
            'no-nested-ternary': 'off',
        },
    },
    ...tseslint.configs.recommended,
    js.configs.recommended
);
```

**Regras Configuradas**:
- **React Hooks**: Verificação de regras dos hooks
- **React Refresh**: Otimização para hot reload
- **TypeScript**: Regras específicas do TypeScript
- **JavaScript**: Regras base do JavaScript

**Características**:
- **TypeScript Support**: Verificação de tipos
- **React Optimized**: Regras específicas para React
- **Modern JavaScript**: Suporte a ES2020
- **Custom Rules**: Regras personalizadas para o projeto

## 🌍 Internacionalização

### 📝 i18next Parser (`i18next-parser.config.cjs`)

```javascript
const locales = require("./locales.json");

module.exports = {
    input: ['src/**/*.{ts,tsx,js,jsx}'],
    output: 'translations/$NAMESPACE.$LOCALE.json',
    
    defaultNamespace: 'messages',
    namespace: ['messages'],
    ...locales,
    keySeparator: ' ',
    nsSeparator: false,
    
    useKeysAsDefaultValue: false,
    defaultValue: (lng, ns, key) => key.replace(/\./g, ' '),
    
    lexers: {
        ts: ['JavascriptLexer'],
        tsx: ['JsxLexer'],
        js: ['JavascriptLexer'],
        jsx: ['JsxLexer']
    },
    
    reactNamespace: true,
    trans: {
        component: 'Trans',
        i18nKey: 'i18nKey',
        defaultsKey: 'defaults'
    }
};
```

**Características**:
- **Auto Extraction**: Extração automática de strings
- **Multiple Formats**: Suporte a JSON e YAML
- **React Integration**: Otimizado para React
- **Key Transformation**: Transformação automática de chaves

### 🔧 i18n Extraction Script (`scripts/i18n-extract.js`)

**Funcionalidades**:
- **Locale Management**: Gerenciamento de idiomas
- **Automatic Parsing**: Parsing automático de arquivos
- **Error Handling**: Tratamento de erros robusto
- **File Updates**: Atualização automática de arquivos

## 🐳 Docker Configuration

### 📦 Dockerfile (`docker/Dockerfile`)

```dockerfile
# ---- Stage 1: Build ----
FROM node:20-slim AS base

WORKDIR /app

# Copy only dependency files first to leverage Docker cache
COPY package.json yarn.lock ./

# Set Yarn cache folder and install dependencies
ENV YARN_CACHE_FOLDER=/usr/local/share/.yarn-cache
RUN mkdir -p $YARN_CACHE_FOLDER && yarn install --immutable

# apt install
RUN apt update -y && apt install curl git fish neovim -y

# Copy the rest of the project and build
COPY . .

# ---- build stage (production build) ----
FROM base AS build
# run build (produces /app/dist)
RUN yarn build

# ---- prod stage (lightweight runtime) ----
FROM node:20-slim AS prod
WORKDIR /app

# copy only dist from build stage (no source, minimal)
COPY --from=build /app/dist /app/dist

# Use a lightweight static server; npx serve avoids global install
CMD ["npx", "serve", "-s", "dist", "-l", "5173"]
```

**Características**:
- **Multi-stage Build**: Otimização de tamanho
- **Layer Caching**: Cache de dependências
- **Production Ready**: Build otimizado para produção
- **Lightweight Runtime**: Imagem final minimalista

### 🐙 Docker Compose (`compose.yaml`)

```yaml
services:
  app:
    container_name: react_app
    build:
      context: .
      dockerfile: docker/Dockerfile
      target: prod
    ports:
      - "5173:5173"
    environment:
      - NODE_ENV=production
    restart: unless-stopped
```

**Características**:
- **Production Environment**: Ambiente de produção
- **Port Mapping**: Mapeamento de portas
- **Auto Restart**: Reinicialização automática
- **Environment Variables**: Variáveis de ambiente

## 🔧 Scripts de Automação

### 🌍 i18n Extract Script

**Localização**: `scripts/i18n-extract.js`

**Funcionalidades**:
- **Argument Parsing**: Parsing de argumentos de linha de comando
- **Locale Management**: Gerenciamento de arquivo de locales
- **i18next Integration**: Integração com i18next-parser
- **Error Handling**: Tratamento robusto de erros

**Uso**:
```bash
# Extrair strings para tradução
yarn i18n:extract

# Com locales específicos
yarn i18n:extract --locales=pt_BR,en_US
```

## 🌐 Environment Variables

### 🔐 Variáveis de Ambiente

```bash
# Backend API
VITE_BACKEND_API_DOMAIN=https://api.streamvibe.com

# Environment
NODE_ENV=production

# Development
VITE_DEV_MODE=true
```

**Uso no Código**:
```typescript
const VITE_BACKEND_API_DOMAIN: string = import.meta.env.VITE_BACKEND_API_DOMAIN;
```

## 📊 Configurações de Performance

### ⚡ Vite Optimizations

- **Tree Shaking**: Eliminação de código não utilizado
- **Code Splitting**: Divisão automática de código
- **Asset Optimization**: Otimização de assets
- **HMR**: Hot Module Replacement otimizado

### 🎯 TypeScript Optimizations

- **Incremental Compilation**: Compilação incremental
- **Project References**: Referências de projeto
- **Strict Mode**: Verificações rigorosas
- **Path Mapping**: Resolução otimizada de paths

### 🔍 ESLint Optimizations

- **Parallel Processing**: Processamento paralelo
- **Cache**: Cache de resultados
- **Incremental**: Verificação incremental
- **TypeScript Integration**: Integração com TypeScript

## 🚀 Deploy Configuration

### 🌐 Production Build

```bash
# Build de produção
yarn build

# Preview local
yarn preview

# Deploy com Docker
docker-compose up
```

### 📦 Build Output

```
dist/
├── assets/
│   ├── index-[hash].js
│   └── index-[hash].css
├── index.html
└── [outros assets]
```

## 🔧 Troubleshooting

### 🐛 Problemas Comuns

1. **TypeScript Errors**:
   - Verificar configuração do tsconfig.json
   - Limpar cache do TypeScript

2. **ESLint Errors**:
   - Verificar configuração do eslint.config.js
   - Executar `yarn lint --fix`

3. **Build Errors**:
   - Verificar dependências
   - Limpar node_modules e reinstalar

4. **Docker Issues**:
   - Verificar Dockerfile
   - Limpar imagens Docker

### 🛠️ Comandos Úteis

```bash
# Limpar cache
yarn cache clean

# Reinstalar dependências
rm -rf node_modules yarn.lock && yarn install

# Verificar tipos
yarn tsc --noEmit

# Lint com fix
yarn lint --fix

# Build e preview
yarn build && yarn preview
```

---

*Todas as configurações foram otimizadas para desenvolvimento eficiente, qualidade de código e deploy confiável, seguindo as melhores práticas da comunidade React/TypeScript.*

