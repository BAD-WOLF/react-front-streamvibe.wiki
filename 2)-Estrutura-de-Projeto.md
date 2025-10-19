# 2) Estrutura de Projeto

## 📁 Visão Geral da Estrutura

O projeto StreamVibe segue uma organização hierárquica clara e consistente, baseada em **Feature-Based Architecture** com separação de responsabilidades bem definida.

## 🗂️ Estrutura de Diretórios

```
StreamVibe/
├── 📁 react-front-streamvibe.wiki/     # Documentação do projeto
├── 📁 src/                             # Código fonte principal
├── 📁 scripts/                         # Scripts de automação
├── 📁 docker/                          # Configurações Docker
├── 📁 node_modules/                    # Dependências (gerado automaticamente)
├── 📄 package.json                     # Configuração do projeto
├── 📄 vite.config.ts                   # Configuração do Vite
├── 📄 tsconfig.json                    # Configuração TypeScript
├── 📄 eslint.config.js                 # Configuração ESLint
├── 📄 compose.yaml                     # Docker Compose
└── 📄 README.md                        # Documentação principal
```

## 🎯 Estrutura Detalhada do `src/`

### 📱 App Layer (`src/app/`)

**Responsabilidade**: Configuração principal da aplicação e roteamento

```
src/app/
├── App.tsx                 # Componente raiz da aplicação
└── AppRoutes.tsx           # Configuração de rotas
```

**Características**:
- Ponto de entrada da aplicação
- Configuração de roteamento centralizada
- Wrapper principal com StrictMode

### 🎭 Features (`src/features/`)

**Responsabilidade**: Módulos de funcionalidades específicas

#### 🔐 Auth Module (`src/features/auth/`)

```
auth/
├── login-register/                    # Login e registro
│   ├── components/
│   │   ├── AnimatedLogo.tsx          # Logo animado
│   │   ├── AuthForm.tsx              # Formulário principal
│   │   ├── AuthSuccess.tsx           # Tela de sucesso
│   │   └── SocialLoginButtons.tsx    # Botões de login social
│   ├── hooks/
│   │   └── useAuthForm.ts            # Hook de gerenciamento de formulário
│   ├── pages/
│   │   └── Auth.tsx                  # Página principal de auth
│   ├── services/
│   │   └── auth.service.ts           # Serviços de API
│   ├── types/
│   │   ├── AuthMode.ts               # Enum de modos (login/register)
│   │   └── UseAuthFormReturn.ts      # Tipos do hook
│   └── utils/
│       └── validateAuth.ts           # Validações de formulário
└── repassword/                       # Recuperação de senha
    ├── components/
    │   ├── EmailRequestForm.tsx      # Formulário de solicitação
    │   ├── RepasswordSuccess.tsx     # Tela de sucesso
    │   └── ResetPasswordForm.tsx     # Formulário de reset
    ├── hooks/
    │   └── useRepassword.ts          # Hook de recuperação
    ├── pages/
    │   └── Repassword.tsx            # Página principal
    ├── services/
    │   └── repassword.service.ts     # Serviços de API
    ├── types/
    │   ├── RepasswordMode.ts         # Enum de modos
    │   └── UseRepasswordReturn.ts    # Tipos do hook
    └── utils/
        └── validateRepassword.ts     # Validações
```

#### 🎬 Content Module (`src/features/Content/`)

```
Content/
├── components/
│   ├── MovieGrid.tsx                 # Grid de filmes
│   └── SectionTitle.tsx              # Título de seção
├── home/
│   ├── components/
│   │   ├── CategoriesSection.tsx     # Seção de categorias
│   │   ├── FeaturedMovies.tsx        # Filmes em destaque
│   │   └── MovieCard.tsx             # Card individual de filme
│   └── pages/
│       └── Home.tsx                  # Página inicial
├── services/
│   └── movieList.service.ts          # Serviço de listagem de filmes
├── types/
│   └── movie.ts                      # Tipos de filme
└── utils/
    └── videoUtils.ts                 # Utilitários de vídeo
```

#### 🎨 Layout Module (`src/features/layout/`)

```
layout/
├── DivineLines.tsx                   # Linhas decorativas
├── Footer.tsx                        # Rodapé da aplicação
└── Header.tsx                        # Cabeçalho da aplicação
```

### 🔧 Shared Layer (`src/shared/`)

**Responsabilidade**: Componentes, tipos e utilitários compartilhados

```
shared/
├── components/
│   └── auth/
│       ├── InputFieldGroup.tsx       # Grupo de campos de input
│       └── PasswordStrengthBar.tsx   # Barra de força da senha
├── styles/
│   ├── globals.css                   # Estilos globais
│   └── ts/
│       └── login/
│           └── LoginPageStyles.ts    # Estilos específicos de login
└── types/
    ├── auth/
    │   ├── index.ts                  # Barrel export de tipos auth
    │   ├── payloads/                 # Tipos de payloads
    │   │   ├── login-register/
    │   │   │   ├── login.ts
    │   │   │   └── register.ts
    │   │   └── repassword/
    │   │       ├── repassword.ts
    │   │       └── repasswordValidate.ts
    │   └── responses/                # Tipos de respostas
    │       ├── login-register/
    │       │   ├── login.ts
    │       │   └── register.ts
    │       └── repassword/
    │           ├── repassword.ts
    │           └── repasswordValidate.ts
    ├── Icon.ts                       # Tipos de ícones
    ├── InputField.ts                 # Tipos de campos de input
    └── Movie.ts                      # Tipos de filme
```

### 🌍 Internationalization (`src/i18n/`)

**Responsabilidade**: Configuração de internacionalização

```
i18n/
└── i18n.ts                          # Configuração principal do i18next
```

## 📋 Convenções de Nomenclatura

### 🎯 Arquivos e Diretórios

- **PascalCase**: Componentes React (`AuthForm.tsx`)
- **camelCase**: Hooks e utilitários (`useAuthForm.ts`)
- **kebab-case**: Diretórios (`login-register/`)
- **snake_case**: Serviços (`auth.service.ts`)

### 🏷️ Componentes

```typescript
// Componentes funcionais com export default
export default function AuthForm(): ReactElement {
    // implementação
}

// Componentes com export nomeado
export const Header: FC = (): ReactElement => {
    // implementação
}
```

### 🔧 Hooks

```typescript
// Prefixo 'use' obrigatório
export function useAuthForm(): UseAuthFormReturn {
    // implementação
}
```

### 📦 Services

```typescript
// Sufixo 'Service' para funções de API
export async function loginService(): Promise<LoginResponse> {
    // implementação
}
```

## 🎨 Padrões de Organização

### 1. **Separation of Concerns**

Cada diretório tem uma responsabilidade específica:
- `components/` - Apenas componentes React
- `hooks/` - Apenas custom hooks
- `services/` - Apenas integrações com API
- `types/` - Apenas definições TypeScript
- `utils/` - Apenas funções utilitárias

### 2. **Barrel Exports**

Uso de arquivos `index.ts` para facilitar imports:

```typescript
// src/shared/types/auth/index.ts
export * from "./payloads/login-register/login.ts";
export * from "./responses/login-register/login.ts";
```

### 3. **Co-location**

Arquivos relacionados ficam próximos:
- Componente e seus tipos na mesma feature
- Hook e seus tipos no mesmo diretório
- Service e seus tipos relacionados

## 🔗 Path Mapping

### Configuração no `tsconfig.json`

```json
{
  "compilerOptions": {
    "paths": {
      "@app/*": ["src/app/*"],
      "@i18n/*": ["src/i18n/*"],
      "@auth/*": ["src/features/auth/*"],
      "@content/*": ["src/features/Content/*"],
      "@layout/*": ["src/features/layout/*"],
      "@shared/*": ["src/shared/*"]
    }
  }
}
```

### Configuração no `vite.config.ts`

```typescript
resolve: {
    alias: {
        '@app': path.resolve(__dirname, 'src/app'),
        '@i18n': path.resolve(__dirname, 'src/i18n'),
        '@auth': path.resolve(__dirname, 'src/features/auth'),
        '@content': path.resolve(__dirname, 'src/features/Content'),
        '@layout': path.resolve(__dirname, 'src/features/layout'),
        '@shared': path.resolve(__dirname, 'src/shared'),
    },
}
```

### Uso nos Imports

```typescript
// Em vez de:
import AuthForm from '../../../features/auth/login-register/components/AuthForm.tsx';

// Use:
import AuthForm from '@auth/login-register/components/AuthForm.tsx';
```

## 📁 Estrutura de Configuração

### 🛠️ Scripts (`scripts/`)

```
scripts/
└── i18n-extract.js                   # Script de extração de traduções
```

### 🐳 Docker (`docker/`)

```
docker/
└── Dockerfile                        # Configuração de container
```

### 📄 Configurações Raiz

```
├── package.json                      # Dependências e scripts
├── package-lock.json                 # Lock file do npm
├── yarn.lock                         # Lock file do yarn
├── tsconfig.json                     # Configuração TypeScript principal
├── tsconfig.app.json                 # Configuração TypeScript da app
├── tsconfig.node.json                # Configuração TypeScript do Node
├── vite.config.ts                    # Configuração do Vite
├── eslint.config.js                  # Configuração do ESLint
├── i18next-parser.config.cjs         # Configuração do parser i18n
├── compose.yaml                      # Docker Compose
├── compose.override.yaml             # Overrides do Docker Compose
└── index.html                        # HTML principal
```

## 🎯 Princípios de Organização

### 1. **Modularidade**
- Cada feature é independente
- Mínima dependência entre módulos
- Interfaces bem definidas

### 2. **Escalabilidade**
- Fácil adição de novas features
- Estrutura consistente
- Padrões replicáveis

### 3. **Manutenibilidade**
- Código organizado e legível
- Responsabilidades claras
- Fácil localização de arquivos

### 4. **Reutilização**
- Componentes compartilhados
- Hooks reutilizáveis
- Tipos centralizados

## 📊 Métricas de Estrutura

- **Total de Features**: 3 (auth, content, layout)
- **Componentes por Feature**: 3-6 componentes
- **Níveis de Aninhamento**: Máximo 4 níveis
- **Path Mapping**: 6 aliases configurados
- **Convenções**: 4 padrões principais

---

*Esta estrutura foi projetada para ser intuitiva, escalável e fácil de manter, seguindo as melhores práticas do ecossistema React e TypeScript.*

