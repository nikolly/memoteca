# Memoteca 💭

Uma aplicação web desenvolvida em Angular para gerenciar e compartilhar pensamentos inspiradores. O Memoteca permite criar, visualizar, editar e excluir pensamentos de forma intuitiva e organizada.

## 📋 Sobre o Projeto

O Memoteca é uma aplicação SPA (Single Page Application) que funciona como um mural de pensamentos, onde usuários podem:

- ✨ Criar novos pensamentos com diferentes modelos visuais
- 📖 Visualizar todos os pensamentos em uma lista organizada
- ✏️ Editar pensamentos existentes
- 🗑️ Excluir pensamentos com confirmação
- 🎨 Escolher entre diferentes temas visuais para cada pensamento

## 🚀 Tecnologias Utilizadas

- **Angular 14.0.0** - Framework principal
- **TypeScript** - Linguagem de programação
- **HTML5 & CSS3** - Estrutura e estilização
- **Angular Forms** - Gerenciamento de formulários
- **Angular Router** - Navegação entre páginas
- **HttpClient** - Comunicação com backend/API
- **JSON Server** (para desenvolvimento) - Mock de API REST

## 📁 Estrutura do Projeto

src/
├── app/
│   ├── componentes/
│   │   ├── cabecalho/           # Cabeçalho da aplicação
│   │   ├── rodape/              # Rodapé da aplicação
│   │   └── pensamentos/
│   │       ├── criar-pensamento/    # Formulário de criação
│   │       ├── editar-pensamento/   # Formulário de edição
│   │       ├── excluir-pensamento/  # Página de confirmação
│   │       ├── listar-pensamento/   # Lista de pensamentos
│   │       └── pensamento/          # Card individual
│   ├── services/                # Serviços da aplicação
│   ├── models/                  # Interfaces e modelos
│   ├── app-routing.module.ts    # Configuração de rotas
│   └── app.module.ts           # Módulo principal
├── assets/                     # Recursos estáticos
└── styles.css                 # Estilos globais

## 🛠️ Funcionalidades

### 📝 Criar Pensamento

- Formulário com campos para conteúdo, autoria e modelo
- Validação de campos obrigatórios
- Seleção de modelos visuais (modelo1, modelo2, modelo3)
- Navegação automática após criação

### 📋 Listar Pensamentos

- Exibição em grid responsivo
- Cards com diferentes temas visuais
- Botões de ação para editar e excluir
- Interface intuitiva e organizada

### ✏️ Editar Pensamento

- Formulário pré-preenchido com dados existentes
- Mesmas validações do formulário de criação
- Atualização em tempo real

### 🗑️ Excluir Pensamento

- Página de confirmação com dados do pensamento
- Opções para confirmar ou cancelar exclusão
- Navegação segura após exclusão

## 🔧 Instalação e Execução

### Pré-requisitos

- Node.js (versão 14 ou superior)
- npm ou yarn
- Angular CLI

### Passos para instalação

#### **Clone o repositório**

```bash
git clone https://github.com/nikolly/memoteca.git
cd memoteca
```

#### **Instale as dependências**

```bash
npm install
```

#### **Configure o backend**

```bash
# Instale o json-server globalmente
npm install -g json-server

# Execute o servidor de dados
json-server --watch db.json --port 3000
```

#### **Execute a aplicação**

```bash
ng serve
```

#### **Acesse no navegador**

<http://localhost:4200>

## 🔀 Rotas Disponíveis

| Rota | Componente | Descrição |
|------|------------|-----------|
| `/` | ListarPensamento | Página inicial com lista de pensamentos |
| `/criarPensamento` | CriarPensamento | Formulário para criar novo pensamento |
| `/pensamentos/editarPensamento/:id` | EditarPensamento | Formulário para editar pensamento |
| `/pensamentos/excluirPensamento/:id` | ExcluirPensamento | Página de confirmação de exclusão |

## 📊 Estrutura de Dados

### Modelo Pensamento

```typescript
interface Pensamento {
  id?: number;
  conteudo: string;
  autoria: string;
  modelo: string; // 'modelo1' | 'modelo2' | 'modelo3'
}
```

## 🎨 Estilos e Temas

O projeto utiliza três modelos visuais para os pensamentos:

- **Modelo 1**: Tema azul
- **Modelo 2**: Tema amarelo  
- **Modelo 3**: Tema verde

Cada modelo possui sua própria paleta de cores e estilização específica.

## 🔨 Comandos Úteis

```bash
# Servidor de desenvolvimento
ng serve

# Build para produção
ng build

# Gerar novo componente
ng generate component nome-do-componente

# Gerar novo serviço
ng generate service nome-do-servico

# Verificar versões
ng version
```

## Memoteca - Compartilhe seus pensamentos! 💭✨
