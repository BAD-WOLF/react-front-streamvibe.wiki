# StreamVibe React Frontend Wiki

## 🎬 Visão Geral

O **StreamVibe** é uma aplicação React moderna de streaming de filmes e séries, construída com TypeScript e arquitetura modular. A aplicação oferece uma experiência de usuário fluida com autenticação completa, interface responsiva e sistema de internacionalização.

## 🚀 Características Principais

- **🎭 Interface Moderna**: Design responsivo com gradientes e animações suaves
- **🔐 Autenticação Completa**: Sistema de login, registro e recuperação de senha
- **🌍 Internacionalização**: Suporte multi-idioma com i18next
- **📱 Responsivo**: Interface adaptável para desktop e mobile
- **⚡ Performance**: Otimizado com Vite e React 19
- **🎨 Styling**: TailwindCSS com sistema de design customizado
- **🔧 TypeScript**: Tipagem forte em toda a aplicação

## 📋 Índice da Wiki

1. **[Arquitetura](1%29-Arquitetura.md)** - Padrões arquiteturais e organização do código
2. **[Estrutura de Projeto](2%29-Estrutura-de-Projeto.md)** - Organização de pastas e convenções
3. **[Features](3%29-Features.md)** - Funcionalidades implementadas e módulos
4. **[Shared Components](4%29-Shared-Components.md)** - Componentes reutilizáveis e sistema de design
5. **[Configuração](5%29-Configuração.md)** - Configurações de build, linting e ferramentas
6. **[Guia de Desenvolvimento](6%29-Guia-de-Desenvolvimento.md)** - Como contribuir e desenvolver

## 🛠️ Stack Tecnológica

### Core
- **React 19.1.0** - Biblioteca principal
- **TypeScript 5.8.3** - Tipagem estática
- **Vite 6.3.5** - Build tool e dev server

### UI & Styling
- **TailwindCSS 4.1.10** - Framework CSS utilitário
- **Framer Motion 12.18.1** - Animações
- **React Icons 5.5.0** - Ícones

### Roteamento & Estado
- **React Router DOM 7.6.2** - Roteamento
- **React Hooks** - Gerenciamento de estado local

### Internacionalização
- **i18next 25.4.0** - Framework de i18n
- **react-i18next 15.7.0** - Integração React

### Desenvolvimento
- **ESLint 9.25.0** - Linting
- **Docker** - Containerização
- **Yarn** - Gerenciador de pacotes

## 🏗️ Arquitetura Geral

A aplicação segue uma **arquitetura modular baseada em features**, onde cada funcionalidade é isolada em seu próprio módulo com:

- **Separação de responsabilidades** clara
- **Reutilização de componentes** através de shared
- **Tipagem forte** com TypeScript
- **Padrões consistentes** de nomenclatura e estrutura

## 🎯 Principais Módulos

### 🔐 Auth (Autenticação)
- Login e registro de usuários
- Recuperação de senha
- Validação de formulários
- Integração com API backend

### 🎬 Content (Conteúdo)
- Exibição de filmes e séries
- Sistema de categorias
- Player de vídeo integrado
- Grid responsivo de conteúdo

### 🎨 Layout (Interface)
- Header com navegação
- Footer com links
- Sistema de linhas decorativas
- Componentes de UI base

## 🚀 Como Começar

```bash
# Instalar dependências
yarn install

# Executar em desenvolvimento
yarn dev

# Build para produção
yarn build

# Executar com Docker
docker-compose up
```

## 📁 Estrutura Rápida

```
src/
├── app/                 # Configuração da aplicação
├── features/            # Módulos de funcionalidades
│   ├── auth/           # Autenticação
│   ├── Content/        # Conteúdo de mídia
│   └── layout/         # Componentes de layout
├── shared/             # Componentes e utilitários compartilhados
└── i18n/              # Configuração de internacionalização
```

## 🔗 Links Úteis

- [Documentação React](https://react.dev/)
- [TailwindCSS Docs](https://tailwindcss.com/)
- [Vite Guide](https://vitejs.dev/guide/)
- [i18next Documentation](https://www.i18next.com/)

---

*Esta wiki é mantida automaticamente e reflete o estado atual do projeto StreamVibe.*

