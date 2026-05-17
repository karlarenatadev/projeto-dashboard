# 🌸 Cozy Daily Dashboard

Um dashboard pessoal de produtividade para iniciar o dia de forma organizada, acolhedora e fofa! Inspirado na estética **Cozy / Kawaii / Sanrio**, este projeto utiliza tecnologias web nativas (HTML, CSS e Vanilla JS) para criar uma interface limpa e integrada com a sua conta do Google.

## 📸 Demonstração do Modelo

<p align="center">
  <img src="img/img1.png" width="48%" />
  <img src="img/img2.png" width="48%" />
  <br>
  <img src="img/img3.png" width="48%" />
  <img src="img/img4.png" width="48%" />
</p>

## ✨ Funcionalidades

- 🎨 **Estética Kawaii:** Paleta de cores em tons pastéis (creme, lavanda, rosa), cantos super arredondados, sombras suaves e a tipografia *Quicksand* para um visual acolhedor e relaxante.
- 🔐 **Integração Real com o Google:** Utiliza as bibliotecas oficiais GSI e GAPI para buscar dados reais (com segurança) da sua conta:
  - Contagem de **E-mails não lidos** na Caixa de Entrada (Gmail).
  - Listagem das **Reuniões do Dia** detalhadas com horários e localização (Google Calendar).
- 🚀 **Auto-Login Inteligente:** Salva seu token de sessão no `localStorage`. Ao recarregar a página (F5), o dashboard restaura a sessão silenciosamente e evita a tela de login.
- 🪄 **Transições em CSS Puro:** A mudança da tela de login inicial para o painel principal utiliza a técnica do *Checkbox Hack* nativo do CSS — uma transição suave sem depender do JavaScript para a renderização visual.
- 💧 **Habit Tracker Interativo:** Controle de ingestão de água e hábitos diários, funcionando estritamente com CSS nativo (`:checked` + `label`).
- 🧠 **Brain Dump & Vibe Check:** Área dedicada para anotações rápidas e indicadores visuais estáticos sobre o "Status da Operação".
- 🎧 **Mini Player Lo-Fi:** Um componente visual decorativo com uma animação *marquee* infinita em CSS.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estrutura semântica e acessível.
- **CSS3:** Estilização baseada em variáveis (`:root`), flexbox, grid e keyframes para animações. Nenhuma biblioteca externa como Bootstrap ou Tailwind foi utilizada!
- **JavaScript (Vanilla):** Apenas para gerenciar o fluxo de OAuth 2.0 e consumir as APIs do Google.
- **Google Cloud APIs:**
  - Google Identity Services (GSI)
  - Gmail API (`gmail.readonly`)
  - Google Calendar API (`calendar.readonly`)

---

## 🚀 Como Rodar Localmente

Para rodar o projeto localmente com os seus próprios dados do Google, siga os passos abaixo:

### 1. Configurar o Google Cloud Console
1. Acesse o [Google Cloud Console](https://console.cloud.google.com/).
2. Crie um novo projeto.
3. No menu **APIs e Serviços > Biblioteca**, pesquise e **Ative** as seguintes APIs:
   - *Gmail API*
   - *Google Calendar API*
4. Vá em **Tela de consentimento OAuth** e configure-a (você pode marcar como "Externo" e adicionar seu próprio e-mail na lista de **Usuários de Teste**).
5. Vá em **Credenciais > Criar Credenciais > ID do cliente OAuth**.
   - Tipo de Aplicativo: **Aplicativo da Web**.
   - Origens JavaScript autorizadas: Adicione `http://localhost:8000`.
6. Copie o **Client ID** gerado.

### 2. Configurar o Projeto
1. Clone ou baixe este repositório.
2. Abra o arquivo `index.html` em um editor de código.
3. Procure pela constante `CLIENT_ID` dentro da tag `<script>` no final do arquivo e cole o seu Client ID gerado no passo anterior:
   ```javascript
   const CLIENT_ID = 'SEU_CLIENT_ID_AQUI.apps.googleusercontent.com';
   ```

### 3. Servir a Aplicação
Como estamos utilizando o sistema de autenticação do Google, o projeto **não pode ser aberto diretamente dando dois cliques no arquivo `index.html`** (protocolo `file://`). Ele precisa rodar em um servidor local.

Se você possui o **Python** instalado, abra o terminal na pasta do projeto e execute:
```bash
python -m http.server 8000
```
Se estiver usando **Node.js**, pode utilizar o `http-server`:
```bash
npx http-server -p 8000
```

Abra o seu navegador e acesse: [http://localhost:8000](http://localhost:8000).

---

## 🎨 Como Customizar

O projeto foi pensado para ser facilmente customizável. Todas as cores e medidas principais estão mapeadas em variáveis de CSS no topo do arquivo `index.html`.

Para alterar a paleta de cores (ex: de rosa para um tema matcha/verde), basta modificar as variáveis na tag `:root`:
```css
:root {
  --bg-cream: #FCF9F9;
  --card-white: #FFFFFF;
  --card-lavender: #EAE4F2;
  --text-dark: #5C5470;
  --accent-pink: #FFC4D9;
  --accent-lilac: #D1C4E9;
  --accent-blue: #C4E3FF;
}
```

---

## 📄 Licença

Este projeto é de uso pessoal e livre para modificações. Divirta-se organizando o seu dia! 🎀
