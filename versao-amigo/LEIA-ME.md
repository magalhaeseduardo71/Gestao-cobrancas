# Gestão de Cobranças — versão para compartilhar

Cópia do app principal, com estas diferenças:

- **Sem área de investidor** (sem cadastro de investidores, sem divisão de lucro,
  sem filtros "Meu capital / De investidor").
- **Chave PIX configurável**: começa vazia; cada um cadastra a sua na aba
  **Clientes → 🔑 Chave PIX → Editar**.
- **Juros de atraso editáveis**: padrão de 5% ao dia (compostos). Para mudar, vá em
  **Clientes → 📈 Juros de atraso → Editar**. Aceita decimais (ex.: 2,5) e 0 para
  não cobrar. O valor fica salvo no Firebase (`config/jurosDia`) e vale para a
  tabela, os alertas, as mensagens de WhatsApp, os recibos e o extrato.
- **Dados totalmente separados**: cada pessoa usa o próprio Firebase. Os dados
  guardados no aparelho (PIN, Face ID, configuração) usam nomes próprios
  (`gca_...`) e nunca se misturam com os do app principal.

Todo o resto é igual: cobranças com juros ou valor fixo, renovar, mensagens de
WhatsApp, recibo, extrato, dashboard, exportar CSV, ocultar valores, PIN/Face ID e
observações (⚠).

---

## Passo 1 — Onde o app vai ficar (escolha UMA opção)

### Opção A (mais simples): usar o link pronto, sem GitHub

O app já está publicado em:

**https://magalhaeseduardo71.github.io/Gestao-cobrancas/versao-amigo/**

Basta abrir esse link. Os dados ficam no Firebase da própria pessoa (passo 2), então
ninguém vê os dados de ninguém.

### Opção B: hospedar no GitHub da própria pessoa

1. Criar uma conta em https://github.com.
2. Clicar em **New repository**, dar um nome (ex.: `cobrancas`), deixar
   **Public** e criar.
3. Clicar em **Add file → Upload files** e enviar o arquivo `index.html` desta
   pasta (precisa se chamar exatamente `index.html`).
4. Ir em **Settings → Pages**, em *Branch* escolher `main` e `/ (root)` e clicar
   em **Save**.
5. Em 1 ou 2 minutos, o link aparece no topo dessa página
   (`https://USUARIO.github.io/cobrancas/`).

## Passo 2 — Criar o Firebase (uma vez só)

1. Acessar https://console.firebase.google.com com uma conta Google e clicar em
   **Criar projeto** (qualquer nome).
2. No projeto, clicar no ícone **</> (Web)**, dar um apelido e clicar em
   **Registrar app**. Copiar o bloco `const firebaseConfig = { ... }`.
3. Menu **Build → Authentication → Começar**: ativar **E-mail/senha**. Na aba
   **Usuários**, clicar em **Adicionar usuário** e criar o e-mail e a senha de acesso.
4. Menu **Build → Realtime Database → Criar banco de dados**: região
   **Estados Unidos**. Na aba **Regras**, colar o bloco abaixo e clicar em **Publicar**:

   ```json
   {
     "rules": {
       ".read": "auth != null",
       ".write": "auth != null"
     }
   }
   ```

## Passo 3 — Primeiro acesso

1. Abrir o link do app.
2. Colar o bloco `firebaseConfig` do passo 2 e clicar em **Conectar**.
3. Entrar com o e-mail e a senha criados no passo 2.
4. Criar o PIN (e ativar o Face ID, se quiser).
5. Na aba **Clientes**, configurar a **Chave PIX** e, se quiser, os **Juros de atraso**.
6. No celular, usar **Compartilhar → Adicionar à Tela de Início** para ele virar um app.
