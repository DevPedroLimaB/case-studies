# 🔐 O certificado SSL que derrubava a integração n8n → ERP em silêncio

**Stack:** n8n · ERP Protheus (TOTVS) · API REST · SSL/TLS  
**Tipo:** Debug de integração corporativa  
**Resultado:** Fluxo de sincronização 100% restabelecido, zero intervenção manual

---

## O problema

Uma automação que sincronizava dados comerciais e financeiros entre sistemas externos e um ERP corporativo parou de funcionar.

Nenhuma mensagem de erro. Nenhum padrão claro de quando acontecia. Só dados parando de bater — em silêncio.

---

## Primeira hipótese (errada)

Fui direto ao fluxo de automação no n8n: revisei nó por nó, variável por variável, mapeamentos de payload.

Resultado: o fluxo estava correto. Horas perdidas investigando o lugar errado.

---

## Descendo a pilha

Subi de camada. Em vez de olhar só a lógica do fluxo, fui pra infraestrutura:

- **Porta TCP** do AppServer do ERP
- **Serviço HTTP REST** exposto para integração
- **Headers e handshake** das requisições entre n8n e ERP

---

## A causa raiz

Um **certificado SSL mal configurado** estava derrubando silenciosamente as requisições entre a automação e o ERP.

O n8n não conseguia estabelecer o handshake TLS com o endpoint do Protheus — e não retornava nenhum erro explícito pro fluxo. As requisições simplesmente não chegavam.

```
0   mensagens de erro reportadas pelo fluxo
100% das sincronizações afetadas
```

---

## A correção

Reconfiguração do certificado SSL no ambiente do AppServer + validação do endpoint REST com requisição direta antes de passar pelo n8n.

Após a correção: comunicação segura restabelecida, fluxo rodando 100% automático.

---

## O que aprendi

Nem todo bug mora na lógica de negócio. A maioria das investigações para no fluxo — mas quem entende a pilha inteira (rede, certificado, infra) resolve o que outros não encontram.

**Automação que aguenta produção é diferente de automação que funciona na demo.**

---

*Outros cases: [voltar ao repositório](../)*
