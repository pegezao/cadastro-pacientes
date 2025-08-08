# 🏥 Sistema de Cadastro de Pacientes

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> Sistema completo de cadastro de pacientes com interface moderna, validações robustas e preparado para integração com inteligência artificial.

## 📋 Índice

- [🎯 Sobre o Projeto](#-sobre-o-projeto)
- [✨ Funcionalidades](#-funcionalidades)
- [🚀 Como Usar](#-como-usar)
- [🛠️ Tecnologias](#️-tecnologias)
- [📁 Estrutura do Projeto](#-estrutura-do-projeto)
- [🎨 Design System](#-design-system)
- [🤖 IA Ready](#-ia-ready)
- [📱 Responsividade](#-responsividade)
- [🔧 Instalação](#-instalação)
- [📖 Documentação](#-documentação)
- [🤝 Contribuindo](#-contribuindo)
- [📄 Licença](#-licença)

## 🎯 Sobre o Projeto

Sistema desenvolvido para clínicas e consultórios médicos, oferecendo uma solução completa para cadastro e gerenciamento de pacientes. O projeto foi estruturado pensando na futura integração com inteligência artificial para análise preditiva de dados médicos.

### 🎯 Objetivos

- ✅ **Cadastro completo** de pacientes em 6 etapas
- ✅ **Validação em tempo real** de todos os campos
- ✅ **Interface responsiva** para desktop, tablet e mobile
- ✅ **Integração com APIs** (ViaCEP para endereços)
- ✅ **Cálculos automáticos** (IMC, idade, categorias)
- ✅ **Preparação para IA** com dados estruturados
- ✅ **Sistema de prontuários** para visualização
- ✅ **Configurações avançadas** do sistema

## ✨ Funcionalidades

### 📝 Cadastro de Pacientes
- **6 etapas organizadas** de formulário
- **Validação inteligente** de CPF, email, telefone
- **Busca automática** de endereço pelo CEP
- **Cálculo automático** de IMC e categoria
- **Listas dinâmicas** para alergias, doenças e medicamentos
- **Máscaras de entrada** para melhor UX

### 📋 Prontuários Médicos
- **Lista visual** de pacientes com cards
- **Busca e filtros** avançados
- **Status dos pacientes** (Ativo, Atenção, Inativo)
- **Informações médicas** resumidas
- **Ações rápidas** para visualizar e editar

### ⚙️ Configurações do Sistema
- **Perfil do usuário** médico
- **Configurações gerais** com switches
- **Segurança** e alteração de senha
- **Gerenciamento de dados** (exportar, importar, limpar)
- **Configurações específicas** para IA

## 🚀 Como Usar

### 📥 Instalação Rápida

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/sistema-cadastro-pacientes.git

# Entre na pasta
cd sistema-cadastro-pacientes

# Abra no navegador
open index.html
```

### 🎮 Navegação

1. **Pacientes** → Cadastro de novos pacientes
2. **Prontuários** → Visualizar prontuários existentes  
3. **Configurações** → Configurar o sistema

### 📝 Cadastro de Paciente

1. **Dados Pessoais** (Etapa 1)
   - Nome completo, CPF, data de nascimento
   - Gênero, tipo sanguíneo

2. **Informações de Contato** (Etapa 2)
   - Email, telefone, celular
   - Contato de emergência

3. **Endereço** (Etapa 3)
   - CEP com busca automática
   - Endereço completo

4. **Dados Médicos** (Etapa 4)
   - Peso, altura, IMC automático
   - Alergias, doenças crônicas, medicamentos

5. **Convênio** (Etapa 5)
   - Plano de saúde (opcional)
   - Dados do convênio

6. **Informações Adicionais** (Etapa 6)
   - Profissão, empregador
   - Observações médicas
   - Consentimento para IA

## 🛠️ Tecnologias

### Frontend
- **HTML5** - Estrutura semântica e acessível
- **CSS3** - Estilos modernos com Flexbox e Grid
- **JavaScript ES6+** - Lógica interativa e validações
- **Font Awesome** - Ícones profissionais
- **Google Fonts** - Tipografia Inter

### APIs Externas
- **ViaCEP** - Busca automática de endereços brasileiros

### Design System
- **Cores:** Paleta profissional com azul primário
- **Tipografia:** Inter (Google Fonts)
- **Componentes:** Botões, cards, formulários padronizados

## 📁 Estrutura do Projeto

```
sistema-cadastro-pacientes/
├── 📄 index.html              # Página principal de cadastro
├── 📄 prontuarios.html        # Lista de prontuários
├── 📄 configuracoes.html      # Configurações do sistema
├── 🎨 styles.css              # Todos os estilos CSS
├── ⚡ script.js               # Lógica JavaScript
├── 📖 README.md               # Documentação principal
├── 📋 DOCUMENTACAO.md         # Documentação técnica
├── 🚫 .gitignore              # Arquivos ignorados pelo Git
└── 📄 LICENSE                 # Licença MIT
```

## 🎨 Design System

### Cores
```css
/* Primária */
--primary-color: #3b82f6;     /* Azul principal */

/* Estados */
--success-color: #10b981;      /* Verde sucesso */
--error-color: #ef4444;        /* Vermelho erro */
--warning-color: #f59e0b;      /* Amarelo aviso */
--info-color: #3b82f6;         /* Azul informação */

/* Neutras */
--text-primary: #1e293b;       /* Texto principal */
--text-secondary: #6b7280;     /* Texto secundário */
--border-color: #e2e8f0;       /* Bordas */
--background: #f8fafc;         /* Fundo */
```

### Componentes
- **Botões:** Primário, Secundário, Perigo
- **Campos:** Input, Select, Textarea com validação
- **Cards:** Pacientes, Configurações, Ações
- **Status:** Sucesso, Erro, Aviso, Info
- **Loading:** Overlay com spinner

## 🤖 IA Ready

### Dados Estruturados
```javascript
{
  patientId: "PAT-1234567890-123",
  personalInfo: {
    name: "Nome Completo",
    age: 30,
    gender: "Masculino",
    contact: "(11) 99999-9999",
    email: "email@exemplo.com"
  },
  medicalInfo: {
    bmi: 24.5,
    bmiCategory: "Peso Normal",
    allergies: ["Pólen", "Penicilina"],
    chronicDiseases: ["Diabetes"],
    medications: ["Insulina"]
  },
  healthProfile: {
    ageGroup: "Adulto",
    riskFactors: ["Diabetes"],
    recommendations: ["Avaliação nutricional"]
  },
  consentForAI: true
}
```

### Fatores de Risco Identificados
- **Obesidade** (IMC > 30)
- **Baixo peso** (IMC < 18.5)
- **Idoso** (idade > 65)
- **Menor de idade** (idade < 18)
- **Alergias múltiplas**
- **Doenças crônicas**

### Recomendações Automáticas
- Avaliação nutricional (obesidade)
- Acompanhamento geriátrico (idosos)
- Avaliação alergológica (alergias)

## 📱 Responsividade

### Breakpoints
```css
/* Desktop */
@media (min-width: 1024px) { ... }

/* Tablet */
@media (min-width: 768px) and (max-width: 1023px) { ... }

/* Mobile */
@media (max-width: 767px) { ... }
```

### Adaptações Mobile
- **Formulário em coluna** única
- **Botões empilhados** verticalmente
- **Cards responsivos** com grid flexível
- **Menu otimizado** para touch

## 🔧 Instalação

### Pré-requisitos
- Navegador moderno (Chrome, Firefox, Safari, Edge)
- Git (para clonar o repositório)

### Passos

1. **Clone o repositório**
```bash
git clone https://github.com/seu-usuario/sistema-cadastro-pacientes.git
```

2. **Navegue até a pasta**
```bash
cd sistema-cadastro-pacientes
```

3. **Abra no navegador**
```bash
# No macOS
open index.html

# No Windows
start index.html

# No Linux
xdg-open index.html
```

### Desenvolvimento

Para desenvolvimento local, você pode usar qualquer servidor HTTP simples:

```bash
# Python 3
python -m http.server 8000

# Node.js (com http-server)
npx http-server

# PHP
php -S localhost:8000
```

## 📖 Documentação

- **[DOCUMENTACAO.md](DOCUMENTACAO.md)** - Documentação técnica completa
- **[README.md](README.md)** - Este arquivo (visão geral)

### Estrutura de Dados
Veja a documentação completa em `DOCUMENTACAO.md` para:
- Estrutura detalhada dos dados
- Validações implementadas
- APIs utilizadas
- Preparação para IA

## 🤝 Contribuindo

### Como Contribuir

1. **Fork** o projeto
2. **Crie** uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. **Push** para a branch (`git push origin feature/AmazingFeature`)
5. **Abra** um Pull Request

### Padrões de Código

- **HTML:** Semântico e acessível
- **CSS:** BEM methodology
- **JavaScript:** ES6+, comentários claros
- **Commits:** Conventional Commits

### Checklist para PR

- [ ] Código testado localmente
- [ ] Responsividade verificada
- [ ] Validações funcionando
- [ ] Documentação atualizada
- [ ] Sem erros de console

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 🎯 Roadmap

### ✅ Implementado
- [x] Formulário multi-etapas
- [x] Validação em tempo real
- [x] Busca automática de CEP
- [x] Cálculo automático de IMC
- [x] Listas dinâmicas
- [x] Design responsivo
- [x] Preparação para IA
- [x] Sistema de prontuários
- [x] Configurações avançadas

### 🔄 Próximas Funcionalidades
- [ ] Banco de dados (SQLite/PostgreSQL)
- [ ] Autenticação de usuários
- [ ] Backup automático
- [ ] Relatórios médicos
- [ ] Integração com IA real
- [ ] Notificações push
- [ ] Modo offline (PWA)
- [ ] API REST
- [ ] Testes automatizados

---

<div align="center">

**Desenvolvido com ❤️ para a comunidade médica**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/seu-usuario)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/seu-usuario)

</div>
