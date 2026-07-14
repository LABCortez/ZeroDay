# ZeroDay App - Código de Produção Completamente Mastigado

Este é o código-fonte completo do **ZeroDay**, o aplicativo PWA (Progressive Web App) focado em neutralizar compras por impulso e gamificar seus dias sem gastos ("Zero Days").

Este app foi projetado sob a premissa de **Custo Zero Real**:
- **Sem Banco de Dados Centralizado:** Todos os dados são salvos localmente no navegador do usuário via `LocalStorage` (100% em conformidade com o GDPR e custo zero de servidor).
- **Sem Assinatura Mensal de No-Code:** Hospedagem 100% gratuita na Vercel ou Netlify.
- **Bypass Premium Simples:** Integração via redirecionamento de URL pós-compra do Lemon Squeezy / Paddle.

---

## 📂 Estrutura do Projeto

1. **`index.html`**: A aplicação inteira (Single Page Application) com uma interface extremamente polida, modo escuro nativo, lógica de Streaks, Quarentena de Desejos (com timer real e botão de simulação para testes rápidos), Gráficos Dinâmicos de Economia (SVG) e Sistema de Compartilhamento ("Recibo de Resiliência").
2. **`manifest.json`**: Arquivo de configuração para permitir que o usuário instale o app no celular como se fosse um app nativo (PWA).
3. **`sw.js`**: Service Worker para garantir suporte offline e carregamento instantâneo.

---

## 🚀 Como Colocar o App no Ar (Em menos de 5 minutos, Custo Zero)

### Passo 1: Testar Localmente
1. Abra a pasta do projeto.
2. Dê um duplo clique no arquivo `index.html` para abrir diretamente no seu navegador, ou use a extensão "Live Server" no VS Code.

### Passo 2: Publicação Grátis na Web (Netlify ou Vercel)
**Método Ultra-Rápido (Netlify):**
1. Vá para [Netlify Drop](https://app.netlify.com/drop).
2. Arraste e solte esta pasta inteira (`zeroday-app`) diretamente na tela.
3. Pronto! Seu app está online com uma URL gratuita (ex: `https://seu-app.netlify.app`).

**Método Profissional (Vercel + Github):**
1. Crie um repositório privado ou público no Github e suba estes arquivos.
2. Crie uma conta gratuita na [Vercel](https://vercel.com).
3. Importe o repositório do Github e clique em **Deploy**.
4. Configure o seu domínio personalizado (comprado na Namecheap/Cloudflare) nas configurações da Vercel.

---

## 💸 Como Configurar a Monetização (Lemon Squeezy)

1. Crie uma conta no [Lemon Squeezy](https://www.lemonsqueezy.com/).
2. Crie um produto digital chamado **"ZeroDay Premium"** com o valor de **4.99€** (Pagamento Único).
3. Na configuração do produto, defina a **Redirect URL** (URL de redirecionamento após a compra bem-sucedida) para:
   `https://seu-dominio.com/#success-auth-992x` (substitua pelo seu domínio real).
4. No código do `index.html`, quando o usuário acessa o app contendo este `#success-auth-992x` na URL, o sistema automaticamente ativa a flag `isPremium: true` no armazenamento local dele e remove a hash da URL para manter a segurança básica.

*Nota: Este modelo elimina a necessidade de servidores complexos de autenticação, reduzindo seu custo de manutenção a absolutamente ZERO.*

---

## 🛠️ Como Testar o "Aha! Moment" Instantaneamente
Para evitar ter que esperar 72 horas para ver a Quarentena de Desejos liberar os itens, adicionamos um botão secreto de **"Simular 72h"** em cada item pendente. Clique nele para expirar o timer imediatamente e testar os fluxos de "Vencer o Impulso" e "Comprar Mesmo Assim".
