---
title: "Como conectar o ChatGPT ao Anki"
linkTitle: "Conectar o ChatGPT ao Anki"
description: "Conecte o ChatGPT ao Anki com o plugin Flashcards for Anki e o add-on do AnkiMCP, para que o ChatGPT leia seus baralhos e crie cards. Sem Node.js."
keywords:
  - conectar chatgpt ao anki
  - anki com chatgpt
  - chatgpt anki
  - flashcards anki com chatgpt
  - acesso remoto anki ia
  - anki mcp
weight: 2
sitemap_priority: 0.8
---

**Conecte o ChatGPT ao Anki com o plugin Flashcards for Anki, para que o ChatGPT leia seus baralhos e crie cards direto do navegador.**

Prefere assistir? O vídeo abaixo está em inglês.

{{< course-video "b2p" >}}

O ChatGPT roda na nuvem, então ele não enxerga o Anki no seu computador. O **add-on** do AnkiMCP resolve isso. Ele roda dentro do Anki e, com um clique, abre um túnel seguro que o ChatGPT consegue acessar. Você liga o túnel, entra na sua conta uma vez e adiciona o **Flashcards for Anki**, o plugin do AnkiMCP no diretório de plugins do ChatGPT.

## O que você precisa

- Uma **conta no ChatGPT**. O plugin foi testado no plano Go.
- **Anki 25.07 ou mais recente**, aberto no seu computador. Baixe em [apps.ankiweb.net](https://apps.ankiweb.net/).
- O **add-on AnkiMCP** para o Anki, código `124672614`. Você instala ele logo abaixo.
- Uma **conta AnkiMCP**. O túnel tem um [plano gratuito e um plano pago](/pt-br/pricing/). Você entra na conta na primeira vez que conectar.

**Tempo:** cerca de 5 minutos.

{{< callout type="info" >}}
**Usa o Hosted Anki?** O seu Anki já roda na nossa nuvem com o add-on instalado, então pule os passos 1 e 2 e vá direto para o [passo 3](#passo-3-adicione-o-plugin-no-chatgpt). Veja [Hosted Anki](/pt-br/docs/hosted-anki/).
{{< /callout >}}

## Por que um túnel?

O ChatGPT roda em um servidor remoto, não na sua máquina. Ele não tem como alcançar o `localhost`, onde o Anki fica. O túnel do add-on repassa as mensagens entre o ChatGPT e o seu Anki local por uma conexão segura e autenticada. Seus cards continuam sob seu controle, e o link é privado da sua conta.

## Passo 1: instale o add-on AnkiMCP

O add-on sobe um pequeno servidor dentro do Anki. Ele inicia sozinho toda vez que você abre o Anki.

1. Abra o Anki.
2. Vá em **Ferramentas (Tools) → Extensões (Add-ons) → Obter extensões... (Get Add-ons...)**
3. Digite este código: `124672614`
4. Clique em **OK** e reinicie o Anki.

<img src="install-ankimcp-addon.png" width="582" alt="Janela Instalar Extensão do Anki com o código 124672614 do add-on AnkiMCP digitado no campo Código." />

## Passo 2: conecte o túnel e entre na sua conta

Agora ligue o túnel para que o ChatGPT consiga alcançar o seu Anki.

1. Vá em **Ferramentas (Tools) → AnkiMCP Server Settings...**
2. Clique em **Connect Tunnel**.
3. Uma janela de login mostra um código de uso único. Clique em **Open Browser** e digite esse código na página que abrir.
4. Aprove o acesso. O add-on guarda o seu login, então você não precisa repetir isso toda vez.

<img src="ankimcp-login-code.png" width="427" alt="Janela Login to AnkiMCP mostrando um código de uso único, um botão Open Browser e o status aguardando autorização." />

## Passo 3: adicione o plugin no ChatGPT

Abra o [chatgpt.com](https://chatgpt.com) no navegador.

1. Na barra lateral esquerda, clique em **Plugins**.

<img src="chatgpt-sidebar-plugins.png" width="740" alt="Barra lateral esquerda do ChatGPT com New chat, Scheduled, Library, Plugins e Explore. Plugins é o quarto item." />

2. Procure por **Flashcards for Anki** e abra o plugin. O certo mostra **By AnkiMCP.ai** embaixo do nome.
3. Clique em **Connect**. A página de login do AnkiMCP abre em uma nova aba.
4. O AnkiMCP pede para você **conceder acesso ao ChatGPT (Grant Access to ChatGPT)**. Entre com a mesma conta que você usou no passo 2 e clique em **Yes**.

<img src="ankimcp-grant-access-chatgpt.png" width="565" alt="Página Grant Access to ChatGPT do AnkiMCP listando Offline Access, Access your Anki via the AnkiMCP tunnel (MCP), Email address, User roles e User profile, com os botões Yes e No." />

5. De volta ao ChatGPT, a página do plugin mostra **Flashcards for Anki connected**. Clique em **Try in chat** para começar uma conversa com ele.

<img src="chatgpt-flashcards-for-anki-plugin.png" width="582" alt="A página do plugin Flashcards for Anki no ChatGPT: o nome com By AnkiMCP.ai embaixo, os botões Settings e Try in chat e três exemplos de pedido, como Show me my Anki decks and how many cards are due." />

## Confira se funcionou

Deixe o Anki aberto, comece um chat, digite `@`, escolha **Flashcards for Anki** na lista e peça: **"Mostre meus baralhos do Anki e quantos cards estão para revisar."**

Se ele disser o nome dos seus baralhos de verdade e a quantidade de cards, a conexão está funcionando. Agora você pode pedir para ele criar cards, buscar na sua coleção ou revisar com você. Mencionar o plugin com `@` diz ao ChatGPT para usá-lo naquela mensagem; depois da primeira vez, ele costuma escolher o plugin sozinho sempre que você falar do Anki.

## Resolva problemas comuns

**O ChatGPT não consegue conectar.**
Confira se o Anki está aberto e se o túnel aparece como conectado em **Ferramentas (Tools) → AnkiMCP Server Settings...**. O túnel só repassa mensagens enquanto o Anki está rodando. Se precisar, conecte o túnel de novo.

**O ChatGPT conecta, mas não vê nenhum baralho.**
O próprio Anki pode estar fechado. Abra o Anki e confirme que o túnel está conectado em **Ferramentas (Tools) → AnkiMCP Server Settings...**.

**O login não abriu meu navegador.**
A janela de login mostra um link e um código reserva. Abra o link e digite o código para aprovar.

## Perguntas frequentes

**Eu preciso pagar?**
O add-on é gratuito. O túnel tem um plano gratuito para começar e um plano pago com limites maiores — veja os [preços](/pt-br/pricing/).

**Já adicionei o AnkiMCP manualmente. Preciso do plugin?**
Não. Os dois alcançam o mesmo Anki com as mesmas ferramentas. Se você adicionar o plugin também, remova o app que você criou manualmente, para o ChatGPT não ficar com duas cópias das mesmas ferramentas.

## Configure manualmente, sem o plugin

Você também pode adicionar o túnel ao ChatGPT por conta própria, como um app MCP. Use este caminho se não encontrar o plugin no seu ChatGPT, por exemplo em um workspace que limita quais plugins você pode adicionar. As ferramentas são as mesmas nos dois casos.

Este caminho precisa do **Modo desenvolvedor (Developer mode)** do ChatGPT. Ele foi testado no plano Plus; para saber quais planos incluem apps MCP, veja a [página Developer mode and MCP apps](https://help.openai.com/en/articles/12584461-developer-mode-and-mcp-apps-in-chatgpt) da OpenAI (em inglês).

Faça primeiro os passos 1 e 2 acima. Este vídeo (em inglês) mostra a configuração manual inteira:

{{< course-video "b2" >}}

### Copie a URL do túnel

O endereço do túnel é o mesmo para todo mundo:

```text
https://tunnel.ankimcp.ai/mcp
```

Pode compartilhar sem medo, porque ele só funciona depois que você entra na conta — as requisições chegam ao seu Anki apenas quando o app de IA está conectado com a **sua** conta. Copie essa URL. Você vai colar ela no ChatGPT a seguir.

<img src="tunnel-connected.png" width="449" alt="AnkiMCP Server Settings com o Cloud Tunnel conectado, mostrando a conta conectada e a URL permanente do túnel https://tunnel.ankimcp.ai/mcp com um botão Copy." />

### Adicione o túnel no ChatGPT

Abra o [chatgpt.com](https://chatgpt.com) no navegador e adicione o túnel como um app MCP.

1. Na barra lateral esquerda, clique em **Plugins**.
2. Na página **Plugins**, clique em **Adicionar (Add)** no canto superior direito e escolha **Criar app MCP (Create MCP App)**. Se **Create MCP App** não aparecer, ative primeiro o **Modo desenvolvedor (Developer mode)** em **Configurações (Settings) → Segurança e login (Security and login)**.

<img src="chatgpt-add-create-mcp-app.png" width="740" alt="Página Plugins do ChatGPT com o menu Add aberto no canto superior direito, mostrando Create plugin, Upload plugin archive e Create MCP App." />

3. A janela **Criar app MCP (Create MCP App)** abre. Preencha assim:
   - **Nome (Name)**: algo como `AnkiMCP.ai`. O ícone e a descrição são opcionais.
   - **Conexão (Connection)**: mantenha **URL do servidor (Server URL)** selecionado e cole a URL do seu túnel. Ignore a opção **Tunnel** — é um recurso do próprio ChatGPT, não o túnel do AnkiMCP.
   - **Autenticação (Authentication)**: deixe em **OAuth**. Não abra **Advanced OAuth settings**; o ChatGPT lê as configurações certas a partir da URL.
   - Marque **Entendi e quero continuar (I understand and want to continue)** para aceitar o aviso de risco do ChatGPT sobre MCP personalizado e clique em **Criar (Create)**.

<img src="chatgpt-create-mcp-app.png" width="609" alt="Janela Create MCP App do ChatGPT com o selo Elevated risk: campos Name e Description, Connection em Server URL, Authentication em OAuth, uma linha Advanced OAuth settings, a caixa I understand and want to continue e os botões Cancel e Create." />

4. O ChatGPT mostra a tela **Connect AnkiMCP.ai**, explicando as permissões. Clique em **Continue to AnkiMCP.ai**.

<img src="chatgpt-connect-ankimcp.png" width="492" alt="Janela Connect AnkiMCP.ai do ChatGPT listando Permissions always respected, You're in control e Connectors may introduce risk, com um botão Continue to AnkiMCP.ai." />

5. O AnkiMCP abre e pede para você **conceder acesso ao ChatGPT (Grant Access to ChatGPT)**. Entre na conta se for pedido e clique em **Yes**.

<img src="ankimcp-grant-access-chatgpt.png" width="565" alt="Página Grant Access to ChatGPT do AnkiMCP listando Offline Access, Access your Anki via the AnkiMCP tunnel (MCP), Email address, User roles e User profile, com os botões Yes e No." />

6. De volta ao ChatGPT, o AnkiMCP.ai aparece em **Instalados (Installed)** na página Plugins. Clique nele para abrir os detalhes, onde o botão **Try in chat** começa uma conversa com o plugin pronto para usar.

<img src="chatgpt-plugins-installed.png" width="430" alt="Página Plugins do ChatGPT com o AnkiMCP.ai em Installed." />

<img src="chatgpt-plugin-try-in-chat.png" width="740" alt="Página de detalhes do plugin AnkiMCP.ai no ChatGPT, mostrando um app chamado AnkiMCP.ai e um botão Try in chat." />

Para conferir, comece um chat, digite `@`, escolha **AnkiMCP.ai** na lista e peça: **"buscar meus baralhos do Anki"**.

<img src="chatgpt-fetch-anki-decks.png" width="682" alt="Uma conversa no ChatGPT: a mensagem do usuário @AnkiMCP.ai fetch anki decks e o ChatGPT respondendo que consegue acessar a coleção do Anki pelo AnkiMCP.ai, listando 42 baralhos com 34.589 cards." />

## Próximos passos

- Não sabe a diferença entre acesso local e remoto? Leia [Acesso remoto x local](/docs/concepts/remote-vs-local/) (em inglês) para escolher o melhor caminho.
- Quer cards melhores? Experimente estes [prompts de IA para o Anki](/pt-br/docs/how-to/anki-ai-prompts/).

---

*Aviso: "Anki" é uma marca registrada da Ankitects Pty Ltd. O AnkiMCP é um projeto independente, criado pela comunidade, e **não** tem vínculo com a Ankitects, nem é endossado ou patrocinado por ela. MCP é um padrão aberto criado pela Anthropic; o AnkiMCP também não tem vínculo com a Anthropic nem é endossado por ela.*
