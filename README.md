<div align="center">

  <!-- Logo do Projeto -->
  <img src="assets/logomax.png" alt="Maximum AI Logo" width="95"/>
  <img src="assets/maxxiatext.png" alt="Maximum AI Texto" width="220"/>

  <h1>MAXIMUM AI — Agente de Aprimoramento Textual</h1>
  <p><strong>Aplicação web minimalista integrada a um Agente de IA para reescrita e formatação corporativa de textos.</strong></p>

  <!-- Badges -->
  <p>
    <img src="https://img.shields.io/badge/Status-Online-0077B6?style=for-the-badge" alt="Status"/>
    <img src="https://img.shields.io/badge/AI_Model-OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI"/>
    <img src="https://img.shields.io/badge/Node.js-Backend%20Security-339933?style=for-the-badge&logo=node.js&logoColor=white" alt="Node.js"/>
    <img src="https://img.shields.io/badge/HTML5%20%2F%20CSS3-Frontend-orange?style=for-the-badge" alt="Frontend"/>
    <img src="https://img.shields.io/badge/Deploy-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel"/>
  </p>

</div>

---

## 📌 Sobre o Projeto

O **Maximum AI** é uma aplicação web minimalista focada no aprimoramento e formatação de textos para ambientes profissionais e corporativos. Partindo das próprias palavras do usuário, o agente de IA produz uma versão formal, clara e polida sem alterar o sentido original da mensagem.

🔗 **Acesse em produção:** https://maximumai.vercel.app

---

## 🔒 Segurança em Primeiro Lugar (Arquitetura do Projeto)

Este projeto nasceu durante meus estudos de integração com APIs de Inteligência Artificial no **DevClub**. Ao analisar a arquitetura inicial proposta nas aulas, identifiquei uma vulnerabilidade crítica: **a exposição direta da API Key no código Front-end**, deixando a credencial visível no navegador e em repositórios públicos.

Para resolver esse problema de engenharia, estruturei uma camada intermediária de proteção:
- 🛡️ **Isolamento com Node.js (`back/`):** Implementação de back-end intermediário responsável por receber a requisição do cliente e se comunicar com a API da IA, mantendo a chave oculta no servidor.
- 📁 **Proteção de Credenciais:** Uso estrito de variáveis de ambiente (`.env`) e `.gitignore` para impedir qualquer vazamento em commits.
- 🧠 **Desenvolvimento Consciente:** Construído por meio de testes práticos, leitura de documentação oficial e uso de assistentes de IA (*Claude, Gemini e Copilot*) estritamente como apoio de depuração e aprendizado arquitetural — priorizando o domínio real sobre cada linha de código.

---

## ✨ Funcionalidades

- 🖋️ **Formatação Formal Direta:** Converte rascunhos informais em textos prontos para e-mails, relatórios e comunicações empresariais.
- ⚡ **Prompt Engineering Direcionado:** Agente configurado para manter fidelidade semântica, evitando alucinações ou floreios desnecessários.
- 🔒 **Proxy Seguro:** Comunicação com o modelo de IA mediada pelo back-end Node.js / Serverless Functions na Vercel.
- 🎨 **Interface Dark Minimalista:** Design responsivo focado em leitura limpa e produtividade.

---

## 🛠️ Tecnologias Utilizadas

- **Frontend:** HTML5 semântico, CSS3 moderno (Flexbox & Dark Theme) e JavaScript (ES6+).
- **Backend & Deploy:** Node.js, Serverless Functions (`vercel.json`), variáveis de ambiente (`.env`).
- **Inteligência Artificial:** API compatível com OpenAI.

---

## 🚀 Como Executar Localmente

### 1. Pré-requisitos
- [Node.js](https://nodejs.org/) instalado na máquina.
- Git instalado.

### 2. Passo a Passo

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/angelogoncalves12/maximumAI.git](https://github.com/angelogoncalves12/maximumAI.git)
   cd maximumAI

```

2. **Instale as dependências:**
```bash
npm install

```


3. **Configure sua Chave de API:**
Crie um arquivo `.env` na raiz do projeto com a sua credencial:
```env
API_KEY=sua_chave_aqui

```


4. **Inicie o servidor Back-end:**
```bash
npm start
# ou execute diretamente o servidor dentro da pasta back/

```


5. **Abra o Frontend:**
Execute o `index.html` utilizando a extensão **Live Server** (VS Code) ou acesse pela porta configurada no servidor local.

---

## 📁 Estrutura do Projeto

```text
maximumAI/
├── assets/                  # Identidade visual e logotipos (logomax.png, maxxiatext.png)
├── back/                    # Camada back-end Node.js para proteção da API Key
├── .gitignore               # Isolamento de node_modules, .env e arquivos sensíveis
├── index.html               # Interface principal do agente
├── about.html               # Página institucional sobre o projeto
├── doacoes.html             # Página de apoio ao desenvolvedor
├── styles.css               # Estilização minimalista (Dark Theme)
├── scripts.js               # Lógica de interação e consumo da rota segura
├── package.json             # Dependências e scripts do projeto
├── vercel.json              # Configuração de rotas e deploy na Vercel
└── README.md                # Documentação oficial

```

---

## 👨‍💻 Autor & Contato

Desenvolvido por **Angelo Clangs (`@clangsdev`)**.

* 📸 **Instagram:** [@clangsdev](https://www.google.com/search?q=https://instagram.com/clangsdev)
* 💼 **LinkedIn:** [Angelo Gonçalves](https://www.linkedin.com/in/angelogoncalves12)
* 🐙 **GitHub:** [@angelogoncalves12](https://github.com/angelogoncalves12)
* ☕ **Apoie o projeto:** [livepix.gg/clangs](https://livepix.gg/clangs)

---
