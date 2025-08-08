# 📋 Documentação Sucinta - Sistema de Cadastro de Pacientes

## 🎯 **Visão Geral**
Sistema completo de cadastro de pacientes com 3 páginas funcionais, preparado para integração com IA.

---

## 📁 **Estrutura de Arquivos**

### **Arquivos Principais:**
- `index.html` - Página de cadastro de pacientes
- `prontuarios.html` - Lista de prontuários médicos  
- `configuracoes.html` - Configurações do sistema
- `styles.css` - Todos os estilos do sistema
- `script.js` - Lógica JavaScript completa

---

## ⚡ **Funcionalidades Principais**

### **1. Cadastro de Pacientes (`index.html`)**
- **6 etapas** de formulário
- **Validação em tempo real** dos campos
- **Busca automática** de endereço pelo CEP
- **Cálculo automático** de IMC
- **Listas dinâmicas** para alergias, doenças, medicamentos
- **Preparação de dados** para IA

### **2. Prontuários (`prontuarios.html`)**
- **Lista visual** de pacientes
- **Busca e filtros** avançados
- **Status dos pacientes** (Ativo, Atenção, Inativo)
- **Ações** para ver e editar prontuários

### **3. Configurações (`configuracoes.html`)**
- **Perfil do usuário** médico
- **Configurações do sistema** com switches
- **Segurança** e alteração de senha
- **Gerenciamento de dados** (exportar, importar, limpar)
- **Configurações específicas** para IA

---

## 🔧 **Tecnologias Utilizadas**

### **Frontend:**
- **HTML5** - Estrutura semântica
- **CSS3** - Estilos responsivos e modernos
- **JavaScript ES6+** - Lógica interativa
- **Font Awesome** - Ícones
- **Google Fonts** - Tipografia Inter

### **APIs Externas:**
- **ViaCEP** - Busca automática de endereços

---

## 🎨 **Design System**

### **Cores:**
- **Primária:** `#3b82f6` (Azul)
- **Sucesso:** `#10b981` (Verde)
- **Erro:** `#ef4444` (Vermelho)
- **Aviso:** `#f59e0b` (Amarelo)

### **Tipografia:**
- **Fonte:** Inter (Google Fonts)
- **Pesos:** 300, 400, 500, 600, 700

### **Componentes:**
- **Botões:** Primário, Secundário, Perigo
- **Campos:** Input, Select, Textarea
- **Status:** Sucesso, Erro, Aviso, Info
- **Cards:** Pacientes, Configurações, Ações

---

## 🚀 **Como Usar**

### **1. Abrir o Sistema:**
```bash
# Abra index.html no navegador
open index.html
```

### **2. Navegação:**
- **Pacientes** → Cadastro de novos pacientes
- **Prontuários** → Visualizar prontuários existentes
- **Configurações** → Configurar o sistema

### **3. Cadastro de Paciente:**
1. Preencha **Dados Pessoais** (Etapa 1)
2. Adicione **Informações de Contato** (Etapa 2)
3. Complete **Endereço** (Etapa 3)
4. Insira **Dados Médicos** (Etapa 4)
5. Configure **Convênio** (Etapa 5)
6. Adicione **Informações Adicionais** (Etapa 6)
7. Clique em **Cadastrar Paciente**

---

## 🔍 **Funcionalidades Específicas**

### **Validação de Campos:**
- **CPF:** Formato 000.000.000-00
- **Telefone:** Formato (00) 00000-0000
- **CEP:** Formato 00000-000
- **Email:** Validação de formato
- **Data:** Não pode ser futura

### **Cálculos Automáticos:**
- **IMC:** Peso ÷ (Altura²)
- **Idade:** Calculada a partir da data de nascimento
- **Categoria IMC:** Abaixo do peso, Normal, Sobrepeso, Obesidade

### **Integração com APIs:**
- **ViaCEP:** Busca automática de endereço
- **Preparação para IA:** Estruturação de dados

---

## 📱 **Responsividade**

### **Breakpoints:**
- **Desktop:** > 1024px
- **Tablet:** 768px - 1024px
- **Mobile:** < 768px

### **Adaptações:**
- **Grid responsivo** para cards de pacientes
- **Formulário em coluna** no mobile
- **Menu hambúrguer** para navegação
- **Botões empilhados** em telas pequenas

---

## 🤖 **Preparação para IA**

### **Dados Estruturados:**
```javascript
{
  patientId: "PAT-1234567890-123",
  personalInfo: { name, age, gender, contact, email },
  medicalInfo: { bmi, bmiCategory, allergies, diseases, medications },
  healthProfile: { ageGroup, riskFactors, recommendations },
  consentForAI: true
}
```

### **Fatores de Risco Identificados:**
- Obesidade (IMC > 30)
- Baixo peso (IMC < 18.5)
- Idoso (idade > 65)
- Menor de idade (idade < 18)
- Alergias múltiplas
- Doenças crônicas

### **Recomendações Automáticas:**
- Avaliação nutricional (obesidade)
- Acompanhamento geriátrico (idosos)
- Avaliação alergológica (alergias)

---

## 🛠️ **Manutenção e Extensões**

### **Adicionar Novo Campo:**
1. Adicione no HTML com `name` e `id`
2. Configure validação no `script.js`
3. Adicione estilos no `styles.css`

### **Nova Página:**
1. Crie arquivo HTML
2. Use estrutura do header existente
3. Adicione link na navegação
4. Configure estilos específicos

### **Nova Funcionalidade:**
1. Adicione método na classe `PatientRegistrationSystem`
2. Configure eventos no `setupEventListeners()`
3. Teste responsividade

---

## 📊 **Estrutura de Dados**

### **Paciente:**
```javascript
{
  // Dados Pessoais
  name: "Nome Completo",
  cpf: "000.000.000-00",
  birthDate: "1990-01-01",
  gender: "Masculino",
  
  // Contato
  email: "email@exemplo.com",
  phone: "(11) 99999-9999",
  
  // Endereço
  cep: "00000-000",
  address: "Rua Exemplo",
  city: "São Paulo",
  state: "SP",
  
  // Médico
  weight: 70,
  height: 170,
  bloodType: "A+",
  allergies: ["Pólen", "Penicilina"],
  chronicDiseases: ["Diabetes"],
  medications: ["Insulina"],
  
  // Convênio
  hasInsurance: true,
  insuranceCompany: "Unimed",
  insurancePlan: "Premium",
  insuranceNumber: "123456789"
}
```

---

## ✅ **Checklist de Funcionalidades**

### **✅ Implementado:**
- [x] Formulário multi-etapas
- [x] Validação em tempo real
- [x] Busca automática de CEP
- [x] Cálculo automático de IMC
- [x] Listas dinâmicas
- [x] Navegação entre páginas
- [x] Design responsivo
- [x] Preparação para IA
- [x] Sistema de status
- [x] Loading states
- [x] Mensagens de erro/sucesso

### **🔄 Futuras Melhorias:**
- [ ] Banco de dados
- [ ] Autenticação de usuários
- [ ] Backup automático
- [ ] Relatórios médicos
- [ ] Integração com IA real
- [ ] Notificações push
- [ ] Modo offline

---

## 🎯 **Conclusão**

Sistema completo e funcional para cadastro de pacientes, com interface moderna, validações robustas e preparado para integração futura com inteligência artificial.

**Tecnologias:** HTML5, CSS3, JavaScript ES6+  
**APIs:** ViaCEP  
**Design:** Responsivo, Moderno, Acessível  
**IA Ready:** ✅ Estruturado para análise de dados
