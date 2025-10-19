# 🚀 Início Rápido

### 📋 Pré-requisitos

- **Node.js**: Versão 18+ (recomendado 20+)
- **Yarn**: Gerenciador de pacotes
- **Git**: Controle de versão
- **Docker**: Para containerização (opcional)

### 🛠️ Instalação

```bash
# Clone o repositório
git clone <repository-url>
cd StreamVibe

# Instale dependências
yarn install

# Inicie o servidor de desenvolvimento
yarn dev
```

### 🌐 Acesso

- **Desenvolvimento**: http://localhost:5173
- **Preview**: http://localhost:4173 (após `yarn build`)

## 🏗️ Estrutura de Desenvolvimento

### 📁 Organização de Código

```
src/
├── app/                 # Configuração da aplicação
├── features/            # Módulos de funcionalidades
│   ├── auth/           # Autenticação
│   ├── Content/        # Conteúdo de mídia
│   └── layout/         # Layout e UI
├── shared/             # Componentes compartilhados
└── i18n/              # Internacionalização
```

### 🎯 Convenções de Nomenclatura

#### 📄 Arquivos e Diretórios
- **PascalCase**: Componentes React (`AuthForm.tsx`)
- **camelCase**: Hooks e utilitários (`useAuthForm.ts`)
- **kebab-case**: Diretórios (`login-register/`)
- **snake_case**: Serviços (`auth.service.ts`)

#### 🏷️ Componentes
```typescript
// Componentes funcionais com export default
export default function ComponentName(): ReactElement {
    // implementação
}

// Componentes com export nomeado
export const ComponentName: FC = (): ReactElement => {
    // implementação
}
```

#### 🔧 Hooks
```typescript
// Prefixo 'use' obrigatório
export function useCustomHook(): CustomHookReturn {
    // implementação
}
```

## 🎨 Padrões de Desenvolvimento

### 1. **Component Composition**

Use composição de componentes para máxima flexibilidade:

```typescript
// ✅ Bom: Composição
<InputFieldGroup
    key={field.id}
    {...field}
    isLoading={isLoading}
    showPassword={showPassword}
    setShowPassword={setShowPassword}
/>

// ❌ Evitar: Props drilling
<ComponentA prop1={prop1} prop2={prop2} prop3={prop3} />
```

### 2. **Custom Hooks Pattern**

Encapsule lógica complexa em hooks customizados:

```typescript
// ✅ Bom: Hook customizado
const authData = useAuthForm(onSubmit, locale, mode);

// ❌ Evitar: Lógica no componente
const [email, setEmail] = useState("");
const [password, setPassword] = useState("");
// ... 50 linhas de lógica
```

### 3. **TypeScript First**

Sempre defina tipos antes de implementar:

```typescript
// ✅ Bom: Interface definida
interface LoginPayload {
    email: string;
    password: string;
}

// ❌ Evitar: any types
const handleLogin = (data: any) => {
    // implementação
}
```

### 4. **Service Layer Pattern**

Separe lógica de API da UI:

```typescript
// ✅ Bom: Service separado
export async function loginService(payload: LoginPayload): Promise<LoginResponse> {
    // lógica de API
}

// ❌ Evitar: API no componente
const handleSubmit = async () => {
    const response = await fetch('/api/login', {
        // lógica de API no componente
    });
}
```

## 🔧 Comandos de Desenvolvimento

### 🚀 Desenvolvimento

```bash
# Iniciar servidor de desenvolvimento
yarn dev

# Build de produção
yarn build

# Preview do build
yarn preview

# Linting
yarn lint

# Linting com fix automático
yarn lint --fix
```

### 🌍 Internacionalização

```bash
# Extrair strings para tradução
yarn i18n:extract

# Com locales específicos
yarn i18n:extract --locales=pt_BR,en_US
```

### 🐳 Docker

```bash
# Build da imagem
docker build -f docker/Dockerfile -t streamvibe .

# Executar container
docker run -p 5173:5173 streamvibe

# Docker Compose
docker-compose up
```

## 🎯 Fluxo de Desenvolvimento

### 1. **Criando uma Nova Feature**

```bash
# 1. Criar estrutura de diretórios
mkdir -p src/features/nova-feature/{components,hooks,pages,services,types,utils}

# 2. Criar arquivos base
touch src/features/nova-feature/pages/NovaFeature.tsx
touch src/features/nova-feature/types/NovaFeatureTypes.ts
touch src/features/nova-feature/services/novaFeature.service.ts
```

### 2. **Criando um Novo Componente**

```typescript
// 1. Definir interface
interface ComponentProps {
    title: string;
    onAction: () => void;
}

// 2. Implementar componente
export default function NovoComponente({ title, onAction }: ComponentProps): ReactElement {
    return (
        <div>
            <h2>{title}</h2>
            <button onClick={onAction}>Action</button>
        </div>
    );
}
```

### 3. **Criando um Novo Hook**

```typescript
// 1. Definir interface de retorno
interface UseNovoHookReturn {
    data: string;
    loading: boolean;
    error: string | null;
    refetch: () => void;
}

// 2. Implementar hook
export function useNovoHook(): UseNovoHookReturn {
    const [data, setData] = useState<string>("");
    const [loading, setLoading] = useState<boolean>(false);
    const [error, setError] = useState<string | null>(null);

    const refetch = useCallback(() => {
        // lógica de refetch
    }, []);

    return { data, loading, error, refetch };
}
```

## 🧪 Testes

### 📋 Estratégia de Testes

```typescript
// 1. Testes de Componente
import { render, screen } from '@testing-library/react';
import AuthForm from '@auth/login-register/components/AuthForm';

describe('AuthForm', () => {
    it('renders login form correctly', () => {
        render(<AuthForm onSubmit={() => {}} locale="pt_BR" mode="login" />);
        expect(screen.getByPlaceholderText('Email')).toBeInTheDocument();
    });
});

// 2. Testes de Hook
import { renderHook } from '@testing-library/react';
import { useAuthForm } from '@auth/login-register/hooks/useAuthForm';

describe('useAuthForm', () => {
    it('initializes with empty values', () => {
        const { result } = renderHook(() => useAuthForm(() => {}, 'pt_BR', 'login'));
        expect(result.current.email).toBe('');
        expect(result.current.password).toBe('');
    });
});

// 3. Testes de Service
import { loginService } from '@auth/login-register/services/auth.service';

describe('loginService', () => {
    it('should login successfully', async () => {
        const mockResponse = { token: 'mock-token', refresh_token: 'mock-refresh' };
        global.fetch = jest.fn().mockResolvedValue({
            ok: true,
            json: () => Promise.resolve(mockResponse)
        });

        const result = await loginService('pt_BR', { email: 'test@test.com', password: 'password' });
        expect(result).toEqual(mockResponse);
    });
});
```

## 🔍 Debugging

### 🛠️ Ferramentas de Debug

#### 1. **React DevTools**
- Instale a extensão do navegador
- Inspecione props e estado dos componentes
- Analise performance com Profiler

#### 2. **TypeScript Errors**
```bash
# Verificar tipos sem build
yarn tsc --noEmit

# Verificar tipos específicos
yarn tsc --noEmit --project tsconfig.app.json
```

#### 3. **ESLint Debugging**
```bash
# Verificar arquivo específico
yarn eslint src/features/auth/login-register/components/AuthForm.tsx

# Debug com verbose
yarn eslint --debug src/
```

#### 4. **Console Logging**
```typescript
// Debug de estado
console.log('Auth state:', { email, password, errors });

// Debug de props
console.log('Component props:', props);

// Debug de API
console.log('API response:', response);
```

## 🚀 Performance

### ⚡ Otimizações

#### 1. **React.memo**
```typescript
// Para componentes que re-renderizam frequentemente
export const ExpensiveComponent = React.memo(({ data }: Props) => {
    return <div>{data}</div>;
});
```

#### 2. **useMemo e useCallback**
```typescript
// Para cálculos caros
const expensiveValue = useMemo(() => {
    return heavyCalculation(data);
}, [data]);

// Para funções que são passadas como props
const handleClick = useCallback(() => {
    onAction(id);
}, [id, onAction]);
```

#### 3. **Lazy Loading**
```typescript
// Para componentes grandes
const LazyComponent = lazy(() => import('./LazyComponent'));

// Uso com Suspense
<Suspense fallback={<div>Loading...</div>}>
    <LazyComponent />
</Suspense>
```

### 📊 Bundle Analysis

```bash
# Analisar bundle
yarn build --analyze

# Verificar tamanho dos chunks
yarn build && ls -la dist/assets/
```

## 🔒 Segurança

### 🛡️ Boas Práticas

#### 1. **Input Validation**
```typescript
// Sempre validar inputs
const validateEmail = (email: string): boolean => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    return emailRegex.test(email);
};
```

#### 2. **XSS Prevention**
```typescript
// Use dangerouslySetInnerHTML com cuidado
<div dangerouslySetInnerHTML={{ __html: sanitizedHtml }} />

// Prefira JSX quando possível
<div>{userContent}</div>
```

#### 3. **Token Management**
```typescript
// Armazenar tokens com segurança
localStorage.setItem('token', token);

// Limpar tokens ao logout
localStorage.removeItem('token');
localStorage.removeItem('refresh_token');
```

## 🌍 Internacionalização

### 📝 Adicionando Novas Traduções

#### 1. **Usar no Código**
```typescript
import { t } from 'i18next';

// Em componentes
<h1>{t('Welcome to StreamVibe')}</h1>

// Com namespace
<h1>{t('auth:Login to your account')}</h1>
```

#### 2. **Extrair Strings**
```bash
# Extrair todas as strings
yarn i18n:extract

# Para idiomas específicos
yarn i18n:extract --locales=pt_BR,en_US
```

#### 3. **Arquivos de Tradução**
```json
// translations/messages.pt_BR.json
{
    "Welcome to StreamVibe": "Bem-vindo ao StreamVibe",
    "Login to your account": "Faça login na sua conta"
}
```

## 🐛 Troubleshooting

### ❌ Problemas Comuns

#### 1. **TypeScript Errors**
```bash
# Limpar cache do TypeScript
rm -rf node_modules/.cache
yarn tsc --noEmit
```

#### 2. **ESLint Errors**
```bash
# Fix automático
yarn lint --fix

# Verificar configuração
yarn eslint --print-config src/App.tsx
```

#### 3. **Build Errors**
```bash
# Limpar e reinstalar
rm -rf node_modules yarn.lock
yarn install
yarn build
```

#### 4. **Docker Issues**
```bash
# Limpar imagens Docker
docker system prune -a

# Rebuild da imagem
docker-compose build --no-cache
```

### 🔧 Comandos de Diagnóstico

```bash
# Verificar versões
node --version
yarn --version

# Verificar dependências
yarn list --depth=0

# Verificar configuração
yarn tsc --showConfig

# Verificar ESLint
yarn eslint --print-config src/App.tsx
```

## 📚 Recursos Úteis

### 🔗 Documentação

- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Vite Guide](https://vitejs.dev/guide/)
- [TailwindCSS Docs](https://tailwindcss.com/docs)
- [i18next Documentation](https://www.i18next.com/)

### 🛠️ Ferramentas

- [React DevTools](https://react.dev/learn/react-developer-tools)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [TailwindCSS Playground](https://play.tailwindcss.com/)
- [ESLint Playground](https://eslint.org/play/)

### 📖 Padrões e Convenções

- [React Patterns](https://reactpatterns.com/)
- [TypeScript Best Practices](https://typescript-eslint.io/rules/)
- [Clean Code Principles](https://clean-code-developer.com/)

## 🤝 Contribuindo

### 📋 Processo de Contribuição

1. **Fork** do repositório
2. **Criar branch** para feature/fix
3. **Implementar** mudanças seguindo padrões
4. **Testar** localmente
5. **Commit** com mensagem descritiva
6. **Push** para branch
7. **Criar Pull Request**

### 📝 Commit Messages

```bash
# Formato: tipo(escopo): descrição

feat(auth): add password strength validation
fix(ui): resolve header scroll issue
docs(readme): update installation instructions
refactor(api): improve error handling
test(auth): add unit tests for login
```

### 🔍 Code Review

- Verificar se segue padrões estabelecidos
- Testar funcionalidade localmente
- Verificar se não quebra funcionalidades existentes
- Validar se documentação está atualizada

---

*Este guia foi criado para facilitar o desenvolvimento e manutenção do StreamVibe, seguindo as melhores práticas da comunidade React/TypeScript.*

