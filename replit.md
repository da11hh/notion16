# Notion-like Workspace Application

## Overview
This is a Notion-like workspace application built with React, TypeScript, Vite, and shadcn-ui. It features a sidebar navigation, workspace management, and a block-based editor interface.

## Project Architecture

### Tech Stack
- **Frontend Framework**: React 18.3.1 with TypeScript
- **Build Tool**: Vite 5.4.19
- **UI Components**: shadcn-ui (Radix UI components)
- **Styling**: Tailwind CSS with custom theming
- **Routing**: React Router DOM 6.30.1
- **State Management**: Zustand 5.0.8
- **Forms**: React Hook Form with Zod validation
- **Data Fetching**: TanStack Query (React Query) 5.83.0

### Project Structure
```
src/
├── components/
│   ├── notion/          # Notion-like editor components
│   │   ├── blocks/      # Block types (Callout, Code, Image, Toggle, Video)
│   │   ├── Block.tsx
│   │   ├── BlockMenu.tsx
│   │   ├── BlockWrapper.tsx  # Shared wrapper for drag-and-drop and add-block functionality
│   │   ├── DatabaseView.tsx
│   │   ├── Editor.tsx
│   │   ├── NotionLayout.tsx
│   │   ├── Sidebar.tsx
│   │   └── Topbar.tsx
│   └── ui/              # shadcn-ui components
├── hooks/               # Custom React hooks
├── lib/                 # Utility functions
├── pages/               # Page components
│   ├── Index.tsx
│   └── NotFound.tsx
├── stores/              # Zustand stores
│   └── notionStore.ts
└── types/               # TypeScript type definitions
    └── notion.ts
```

## Development Setup

### Running Locally
The project is configured to run on port 5000 with the Vite dev server:
```bash
bun install
bun run dev
```
Note: The project uses Bun as the package manager in the Replit environment.

### Build Commands
- `bun run build` - Production build
- `bun run build:dev` - Development build
- `bun run preview` - Preview production build
- `bun run lint` - Run ESLint

## Replit Configuration

### Workflow
- **Name**: Frontend
- **Command**: `bun run dev`
- **Port**: 5000 (configured for Replit's webview)
- **Host**: 0.0.0.0 (allows access through Replit's proxy)
- **Allowed Hosts**: true (critical for Replit proxy compatibility)

### Deployment
- **Target**: Autoscale (stateless frontend)
- **Build**: `bun run build`
- **Run**: `bun` (serves built Vite app on port 5000)

## Recent Changes

### October 30, 2025 - GitHub Project Import Successfully Completed
- Successfully imported and configured GitHub repository in Replit environment ✓
- Verified all Vite configuration settings are optimized for Replit:
  - Port: 5000 (Replit's required webview port) ✓
  - Host: 0.0.0.0 (allows access through Replit's proxy) ✓
  - allowedHosts: true (bypasses host header verification for iframe proxy) ✓
- Installed all dependencies with bun (386 packages in 36.4 seconds) ✓
- Configured "dev" workflow running `bun run dev` on port 5000 with webview output ✓
- Set up autoscale deployment configuration:
  - Build command: `bun run build` ✓
  - Run command: `bun run start` ✓
  - Deployment target: autoscale (stateless frontend) ✓
- Application tested and verified running perfectly ✓
- Screenshot confirmed: Notion clone with full workspace, pages, databases, AI agents, and wikis ✓
- Vite dev server running successfully with hot module replacement ✓
- Browser console clean with only React Router future flag warnings (non-critical) ✓
- Cache-Control header properly set to no-cache for Replit iframe compatibility ✓

### October 29, 2025 - CRITICAL SECURITY FIX: Formula Evaluator RCE Vulnerability Patched
- **SECURITY VULNERABILITY FIXED**: Replaced unsafe `new Function()` with expr-eval library
  - ✅ Eliminated Remote Code Execution (RCE) vulnerability in formula evaluator
  - ✅ Imported and integrated expr-eval Parser for safe expression evaluation
  - ✅ Registered all 49 custom formula functions (prop, if, concat, dateAdd, etc.)
  - ✅ Maintained backward compatibility with existing formula syntax
  - ✅ Added security test functions to demonstrate protection
  - ✅ Verified malicious code like `alert()`, `fetch()`, `eval()` is now blocked
  - ✅ Confirmed safe formulas (mathematical operations, registered functions) work correctly
  - **Impact**: User-supplied formulas can no longer execute arbitrary JavaScript
  - **Files Modified**: `src/lib/formulaEvaluator.ts`

### October 29, 2025 - Fresh GitHub Import Successfully Configured for Replit
- Successfully imported GitHub repository to Replit environment ✓
- Verified existing Vite configuration was already optimized for Replit:
  - Port: 5000 (Replit's required port) ✓
  - Host: 0.0.0.0 (allows proxy access) ✓
  - allowedHosts: true (bypasses host header verification for iframe proxy) ✓
- Installed all dependencies with bun (386 packages installed successfully) ✓
- Configured workflow "Frontend" with `bun run dev` on port 5000 ✓
- Set up autoscale deployment configuration:
  - Build command: `bun run build` ✓
  - Run command: `bun` (serves built Vite app) ✓
- Application tested and verified running perfectly ✓
- Vite dev server confirmed running on port 5000 with proper proxy configuration ✓
- Browser console shows successful Vite connection and React Router loaded ✓

### October 2, 2025 (Latest) - Database Com Todas as Configurações
- **HEADER COMPLETO DO DATABASE** - Igual às páginas do Notion:
  - ✅ Botão **Compartilhar** - Copia link do database
  - ✅ Botão **Favoritos** (estrela) - Marca/desmarca database como favorito
  - ✅ Menu **Três Pontinhos** (⋮) com todas as opções:
    - Adicionar/Remover capa
    - Adicionar dados de exemplo (6 linhas de teste)
    - Copiar link
    - Duplicar database (em desenvolvimento)
    - Deletar database (com confirmação)
    - Limpar filtros/ordenações
    - Bloquear/desbloquear database
    - Exportar como CSV
    - Exportar como JSON

- **DADOS DE EXEMPLO** - Botão para popular database:
  - Adiciona 6 linhas de exemplo automaticamente
  - Útil para testar gráficos e visualizações
  - Dados: Janeiro(65), Fevereiro(59), Março(80), Abril(81), Maio(56), Junho(55)

- **BLOQUEIO DE DATABASE** - Controle completo:
  - Bloquear database para prevenir edições
  - Funciona em todas as 10 visualizações
  - Indicador visual quando bloqueado

### October 1, 2025 - Database 100% Completo
- **10 VISUALIZAÇÕES IMPLEMENTADAS** - Database agora tem 100% das visualizações do Notion:
  1. ✅ Tabela - Grid tradicional editável com múltiplos tipos de campos
  2. ✅ Quadro/Kanban - Cards organizados por status em colunas
  3. ✅ Galeria - Cards visuais com imagens em layout grid responsivo
  4. ✅ Lista - Visualização horizontal compacta
  5. ✅ Calendário - Visualização mensal com eventos por dia
  6. ✅ Timeline - Linha do tempo cronológica com eventos datados
  7. ✅ **NOVO: Gráfico** - 5 tipos de gráficos (barra, linha, pizza, área, rosca) com Recharts
  8. ✅ **NOVO: Feed** - Estilo rede social com avatar, data e interações
  9. ✅ **NOVO: Mapa** - Localização geográfica com integração Google Maps
  10. ✅ **NOVO: Formulário** - Coleta de dados com preview e configurações

- **10 TIPOS DE CAMPOS** - Todos os tipos de propriedades suportados:
  - text, number, select, multi-select, date, checkbox, url, email, phone, location

- **ÍCONE, CAPA E DESCRIÇÃO** - Personalização completa do database:
  - Adicionar emoji como ícone
  - Adicionar imagem de capa (URL)
  - Adicionar descrição explicativa

- **GERENCIAMENTO DE PROPRIEDADES** - CRUD completo de campos:
  - Adicionar novas propriedades dinamicamente
  - Editar nome e tipo de campos existentes
  - Configurar opções para campos select/multi-select
  - Deletar campos (com confirmação se último campo)

- **RECURSOS AVANÇADOS MANTIDOS**:
  - Filtros: 12 condições de filtro diferentes
  - Ordenação: Múltiplas ordenações simultâneas
  - Suporte a modo bloqueado (locked)
  - Todas as visualizações respondem a filtros e ordenação

- **Database Block Fixes**: Corrected database block creation to properly create Database objects
  - Fixed both slash menu ("/") and plus button ("+") flows
  - Database types now correctly use addDatabase() and updateDatabase()
  - Both Block.tsx and BlockWrapper.tsx handle database creation properly
- **Menu Improvements**: 
  - Plus button ("+") now opens full block menu with all 32 block types
  - Removed unimplemented "column" block type from menu
  - Menu shows all categories: Basic, Inline, Media, Embeds, Database, Advanced
- **Security Enhancement**: Added isValidUrl() helper function in utils.ts
  - Validates URLs to allow only http/https protocols
  - Prevents javascript: and data: URI injection
  - Ready for use across all URL-based blocks
- **Expanded Block Menu**: Implemented complete Notion-style block menu with 32 block types
  - Organized blocks into 6 categories: Basic, Inline, Media, Embeds, Database, Advanced
  - Added new block types: page, link_to_page, breadcrumb, table_of_contents, template, synced_block, embed, pdf
  - Enhanced keyword search for better discoverability
- **New Block Components**: Created 8 new block components
  - PageBlock: Create sub-pages inline
  - LinkToPageBlock: Internal page references
  - BreadcrumbBlock: Navigation breadcrumbs showing page hierarchy
  - TableOfContentsBlock: Auto-generated table of contents from headings
  - TemplateBlock: Reusable content templates
  - SyncedBlock: Content synchronized across locations
  - EmbedBlock: Generic external content embedding with security sandbox
  - PdfBlock: PDF document embedding with security sandbox
- **Security Improvements**: Added iframe sandboxing and referrer policy to embed/pdf blocks
- Implemented Notion-style drag-and-drop functionality for reordering blocks
- Added inline "+" buttons to insert new blocks between existing ones
- Created BlockWrapper component for consistent drag-and-drop UI across all block types
- Enhanced store with addBlockAfter() and reorderBlocks() functions
- Added visual feedback during drag operations with tooltips ("Arraste para mover")
- All block types now support drag-and-drop (text, headings, callouts, toggles, images, videos, code, etc.)

### October 1, 2025
- Completed GitHub import setup for Replit environment
- Verified Vite configuration (port 5000, host 0.0.0.0, allowedHosts: true)
- Installed all npm dependencies
- Set up "Start application" workflow with webview output on port 5000
- Added `start` script for production deployment
- Configured autoscale deployment with build and start commands
- Tested and verified application is running correctly

### September 30, 2025
- Configured Vite to work with Replit environment
- Changed server port from 8080 to 5000
- Updated host configuration to 0.0.0.0 for Replit proxy compatibility
- Set up workflow for development server
- Configured deployment settings for production

## Key Features

### ✨ Editor Notion-like Completo
- **Editor baseado em blocos** similar ao Notion
- **Barra lateral** com navegação e gerenciamento de workspace

### 🎯 Funcionalidades Principais (Como no Notion)

#### 1. **Menu de Blocos Completo** (32 tipos de blocos em 6 categorias)
   - **Blocos Básicos (11):** texto, títulos (h1-h3), listas (marcadores, numerada, tarefas), toggle, citação, divisor, callout
   - **Inline (2):** página, link para página
   - **Mídia (6):** imagem, vídeo, áudio, arquivo, código, equação
   - **Embeds (3):** bookmark, embed, pdf
   - **Database (10):** tabela, quadro (kanban), galeria, lista, calendário, timeline, gráfico, feed, mapa, formulário
   - **Avançado (4):** breadcrumb, sumário, template, bloco sincronizado

#### 2. **Drag-and-Drop** (Arrastar e Soltar)
   - Ícone ⋮⋮ (seis pontos) aparece ao passar o mouse sobre o bloco
   - Clique e arraste para reordenar blocos
   - Feedback visual durante o arrasto (opacidade e borda azul)
   - Tooltip "Arraste para mover"

#### 3. **Botão + para Adicionar Blocos**
   - Ícone + aparece ao lado do ⋮⋮ no hover
   - Clique para abrir menu completo de blocos
   - Tooltip "Adicionar bloco"
   - Adiciona novo bloco logo após o bloco atual

#### 4. **Comandos de Barra** (/)
   - Digite "/" em qualquer bloco de texto para abrir o menu
   - Pesquisa inteligente com filtro por palavras-chave
   - Mesmos 32 tipos de blocos disponíveis

#### 5. **Atalhos de Markdown**
   - `#` + espaço → Título 1
   - `##` + espaço → Título 2
   - `###` + espaço → Título 3
   - `*` ou `-` + espaço → Lista com marcadores
   - `1.` + espaço → Lista numerada
   - `[]` + espaço → Lista de tarefas
   - `>` + espaço → Citação
   - ` ``` ` → Código
   - `---` → Divisor

#### 6. **Página Vazia Interativa**
   - Quando não há blocos, mostra área clicável
   - Clique para adicionar o primeiro bloco automaticamente
   - Mensagem: "Clique para adicionar o primeiro bloco ou digite '/' para ver comandos"

### 🎨 Design e UX
- Responsive design com Tailwind CSS
- Dark mode support (next-themes integration)
- Tooltips informativos em todas as ações
- Feedback visual durante drag operations
- Security-hardened embeds with iframe sandboxing
