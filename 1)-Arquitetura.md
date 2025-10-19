# 1) Arquitetura

## 🏗️ Visão Geral da Arquitetura

O StreamVibe utiliza uma **arquitetura modular baseada em features** (Feature-Based Architecture), onde cada funcionalidade principal é isolada em seu próprio módulo independente. Esta abordagem promove:

- **Separação clara de responsabilidades**
- **Reutilização de código**
- **Manutenibilidade**
- **Escalabilidade**
- **Testabilidade**

## 🎯 Padrões Arquiteturais

### 1. Feature-Based Architecture

Cada feature é um módulo completo e independente:

```
src/features/
├── auth/              # Módulo de autenticação
├── Content/           # Módulo de conteúdo
└── layout/            # Módulo de layout
```

### 2. Shared Components Pattern

Componentes reutilizáveis centralizados:

```
src/shared/
├── components/        # Componentes compartilhados
├── types/            # Tipos TypeScript compartilhados
└── styles/           # Estilos globais e utilitários
```

### 3. Barrel Exports

Uso de arquivos `index.ts` para facilitar imports:

```typescript
// src/shared/types/auth/index.ts
export * from "./payloads/login-register/login.ts";
export * from "./responses/login-register/login.ts";
```

## 🔧 Estrutura de Módulos

### Padrão de Organização por Feature

Cada feature segue uma estrutura consistente:

```
feature/
├── components/        # Componentes específicos da feature
├── hooks/            # Custom hooks
├── pages/            # Páginas/views
├── services/         # Integração com APIs
├── types/            # Tipos específicos da feature
└── utils/            # Utilitários específicos
```

### Exemplo: Módulo Auth

```
src/features/auth/
├── login-register/
│   ├── components/
│   │   ├── AnimatedLogo.tsx
│   │   ├── AuthForm.tsx
│   │   ├── AuthSuccess.tsx
│   │   └── SocialLoginButtons.tsx
│   ├── hooks/
│   │   └── useAuthForm.ts
│   ├── pages/
│   │   └── Auth.tsx
│   ├── services/
│   │   └── auth.service.ts
│   ├── types/
│   │   ├── AuthMode.ts
│   │   └── UseAuthFormReturn.ts
│   └── utils/
│       └── validateAuth.ts
└── repassword/
    └── [estrutura similar]
```

## 🎨 Padrões de Design

### 1. Component Composition

Uso de composição de componentes para máxima flexibilidade:

```typescript
// Exemplo: AuthForm compõe InputFieldGroup
<InputFieldGroup
    key={field.id}
    {...field}
    isLoading={isLoading}
    showPassword={showPassword}
    setShowPassword={setShowPassword}
/>
```

### 2. Custom Hooks Pattern

Lógica de negócio encapsulada em hooks customizados:

```typescript
// useAuthForm.ts
export function useAuthForm(onSubmit: () => void, locale: string, mode: AuthMode): UseAuthFormReturn {
    // Lógica de estado e validação
    return { /* estado e handlers */ };
}
```

### 3. Service Layer Pattern

Separação clara entre UI e lógica de negócio:

```typescript
// auth.service.ts
export async function loginService(locale: string, payload: LoginPayload): Promise<LoginResponse> {
    // Lógica de API
}
```

## 🔄 Fluxo de Dados

### 1. Unidirectional Data Flow

```
User Action → Hook → Service → API → State Update → UI Re-render
```

### 2. State Management

- **Local State**: useState para estado de componente
- **Custom Hooks**: Para lógica complexa compartilhada
- **Context**: Para estado global (quando necessário)

### 3. Props Drilling Prevention

Uso de hooks customizados para evitar prop drilling:

```typescript
// Em vez de passar props através de múltiplos componentes
const authData = useAuthForm(onSubmit, locale, mode);
```

## 🌐 Roteamento e Navegação

### 1. React Router DOM

Configuração centralizada de rotas:

```typescript
<Routes>
    <Route path='/:_locale?/home' element={<Home/>}/>
    <Route path='/:_locale?/auth' element={<Auth/>}/>
    <Route path="/:_locale?/auth/repassword/:token?" element={<Repassword/>}/>
</Routes>
```

### 2. Internationalized Routes

Suporte a rotas localizadas:

- `/:locale/home` - Rota com idioma específico
- `/home` - Rota padrão (fallback)

## 🎭 Styling Architecture

### 1. TailwindCSS + Custom Styles

```typescript
// LoginPageStyles.ts
export const gradients = {
    gradiente1: "bg-gradient-to-br from-[#667EEA] to-[#764BA2]",
    gradiente2: "bg-gradient-to-br from-[#F7797D] to-[#FBD786]",
};
```

### 2. CSS-in-TS Pattern

Estilos complexos em TypeScript para type safety:

```typescript
export const inputContainer = (focused: boolean, hasError: boolean) => {
    return `relative mb-6 transition-all rounded-lg ${focused ? "ring-4 ring-indigo-400" : ""}`;
};
```

## 🔧 Configuração e Build

### 1. Path Mapping

Aliases configurados para imports limpos:

```typescript
// tsconfig.json
"paths": {
    "@app/*": ["src/app/*"],
    "@auth/*": ["src/features/auth/*"],
    "@content/*": ["src/features/Content/*"],
    "@layout/*": ["src/features/layout/*"],
    "@shared/*": ["src/shared/*"]
}
```

### 2. Vite Configuration

Configuração otimizada para desenvolvimento e produção:

```typescript
// vite.config.ts
export default defineConfig({
    plugins: [yaml(), react(), tailwindcss()],
    resolve: {
        alias: { /* path mappings */ }
    }
});
```

## 🌍 Internacionalização

### 1. i18next Integration

Configuração automática de recursos de tradução:

```typescript
// i18n.ts
const modules = import.meta.glob('../../translations/**/*.{json,yaml,yml}', {eager: true});
```

### 2. Dynamic Language Detection

Detecção automática de idioma baseada na URL:

```typescript
const initialLng = (() => {
    const m = window.location.pathname.match(/^\/([^/]+)(\/|$)/);
    return m?.[1] && resources[m[1]] ? m[1] : 'pt_BR';
})();
```

## 🚀 Performance Patterns

### 1. Code Splitting

Lazy loading automático com Vite:

```typescript
// Import dinâmico de módulos de tradução
const modules = import.meta.glob('../../translations/**/*.{json,yaml,yml}');
```

### 2. Bundle Optimization

- Tree shaking automático
- Minificação em produção
- Otimização de assets

### 3. Development Experience

- Hot Module Replacement (HMR)
- Fast refresh
- TypeScript checking em tempo real

## 🔒 Segurança

### 1. Type Safety

TypeScript em toda a aplicação para prevenir erros:

```typescript
interface LoginPayload {
    email: string;
    password: string;
}
```

### 2. Input Validation

Validação tanto no frontend quanto preparação para backend:

```typescript
const validation = validateAuth(email, password, confirmPassword, mode);
```

### 3. Token Management

Gerenciamento seguro de tokens de autenticação:

```typescript
localStorage.setItem("token", resp.token);
localStorage.setItem("refresh_token", resp.refresh_token);
```

## 📱 Responsive Design

### 1. Mobile-First Approach

Design responsivo com TailwindCSS:

```typescript
className="grid grid-cols-1 md:grid-cols-3 gap-6"
```

### 2. Flexible Layouts

Uso de CSS Grid e Flexbox para layouts adaptáveis:

```typescript
className="min-h-screen flex items-center justify-center"
```

## 🧪 Testabilidade

### 1. Component Isolation

Cada componente é testável independentemente

### 2. Hook Testing

Custom hooks podem ser testados isoladamente

### 3. Service Mocking

Services podem ser facilmente mockados para testes

---

*Esta arquitetura foi projetada para ser escalável, maintível e performática, seguindo as melhores práticas do ecossistema React.*

