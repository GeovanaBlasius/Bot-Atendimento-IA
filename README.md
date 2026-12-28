# Bot de Atendimento com IA

Chatbot de atendimento para WhatsApp da Blasfen (lubrificantes industriais) que responde clientes com um menu, busca no catálogo e usa a API da OpenAI para perguntas abertas.

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933) ![OpenAI](https://img.shields.io/badge/OpenAI-API-412991) ![Status](https://img.shields.io/badge/status-prot%C3%B3tipo%20acad%C3%AAmico-lightgrey)

## Contexto

Projeto da disciplina **Projeto Aplicado I** do curso de Ciência da Computação do IFC Campus Rio do Sul. É a primeira versão do bot; a versão com MySQL e painel ligado ao banco está em [Bot-Atendimento-WhatsApp](https://github.com/GeovanaBlasius/Bot-Atendimento-WhatsApp).

## Funcionalidades

- Atendimento automático no WhatsApp (via `whatsapp-web.js`, login por QR Code).
- Horário comercial: fora das 8h–18h responde com um aviso de horário.
- Menu ao receber uma saudação (oi, olá, bom dia...):
  1. envia o catálogo em PDF (`catalogo.pdf`);
  2. avisa que vai encaminhar para um atendente humano;
  3. dúvidas sobre produtos.
- Busca pelo nome do produto em `catalogo.json`.
- Perguntas fora do fluxo vão para a API da OpenAI (`gpt-3.5-turbo`) com um prompt de atendente da Blasfen.
- Cada resposta da IA é registrada em `historico.json` (criado em tempo de execução).
- Painel web (`painel.js`, Express, porta 3000) com total de atendimentos, os 10 últimos e os produtos mais buscados.

## Stack

- Node.js
- [whatsapp-web.js](https://github.com/pedroslopez/whatsapp-web.js) + `qrcode-terminal`
- Axios (API da OpenAI)
- Express (painel)

## Pré-requisitos

- Node.js 18 ou mais novo
- Um número de WhatsApp para escanear o QR Code
- Chave da API da OpenAI

## Configuração

A chave da OpenAI **não fica no código**: é lida da variável de ambiente `OPENAI_KEY` (modelo em [`.env.example`](.env.example)). O projeto não usa `dotenv`, então exporte a variável antes de rodar.

Linux / macOS:

```bash
export OPENAI_KEY=sua_chave
```

Windows (PowerShell):

```powershell
$env:OPENAI_KEY = "sua_chave"
```

Com Node.js 20.6 ou mais novo também dá para copiar `.env.example` para `.env`, preencher e rodar `node --env-file=.env bot02.js`. O `.env` está no `.gitignore`.

## Como rodar

O `package.json` ainda não declara dependências, então instale-as explicitamente:

```bash
npm install whatsapp-web.js qrcode-terminal axios express
node bot02.js      # bot
node painel.js     # painel em http://localhost:3000 (em outro terminal)
```

Escaneie o QR Code que aparece no terminal com o WhatsApp.

## Testes

Ainda não há testes automatizados.

## Estrutura

```
.
├── bot02.js        # bot do WhatsApp e chamada à OpenAI
├── painel.js       # painel web (Express) que lê historico.json
├── historico.js    # vazio (o histórico é gravado em historico.json)
├── catalogo.json   # texto do catálogo
├── catalogo.pdf    # catálogo enviado ao cliente (opção 1)
├── .env.example    # modelo da variável de ambiente
└── package.json
```

## Status e próximos passos

Protótipo acadêmico. Pontos conhecidos:

- `catalogo.json` guarda o texto do PDF em uma única chave, mas `buscarNoCatalogo` espera uma lista em `catalogo.produtos`; a busca precisa desse formato para funcionar.
- Declarar as dependências no `package.json` e criar um script `start`.
- Escapar o texto das mensagens exibidas no painel.

## Autoria

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul.
