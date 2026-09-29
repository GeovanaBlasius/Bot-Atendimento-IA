# Bot de Atendimento com IA

Chatbot de atendimento para WhatsApp que responde clientes com base em um catálogo de produtos e usa IA (OpenAI) para perguntas abertas.

**Disciplina:** Projeto Aplicado I  
**Tecnologias:** Node.js, whatsapp-web.js, OpenAI API

## Funcionalidades

- Responde saudações e informa o horário de atendimento (8h às 18h)
- Busca produtos pelo nome em `catalogo.json` e envia a descrição
- Envia o catálogo em PDF
- Usa a API da OpenAI para responder perguntas fora do fluxo padrão
- Guarda o histórico de conversas (`historico.js`) e oferece um painel (`painel.js`)

## Como executar

1. Configure sua chave da OpenAI no código ou em variável de ambiente.
2. Instale as dependências e rode o bot:

```bash
npm install whatsapp-web.js qrcode-terminal axios express
node bot02.js
```

3. Escaneie o QR Code que aparece no terminal com o WhatsApp.

---

Desenvolvido por [Geovana Blasius](https://github.com/GeovanaBlasius) · Ciência da Computação, IFC Campus Rio do Sul
