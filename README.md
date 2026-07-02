# 🤝 Onboarding Completo de Cliente Novo

> Do primeiro contato ao contrato assinado em 48h: checagem de conflito de interesses, KYC, coleta de documentos por tipo de causa e formalização (honorários + procuração + LGPD) em uma esteira só, com evidência de cada etapa.

**No dia a dia:** *Um empresário chega indicado por outro cliente e quer contratar "para ontem". Antes de qualquer conversa de mérito, você roda a checagem: a skill cruza o nome com a base e avisa — a empresa dele é parte contrária num caso do escritório de 2023. Constrangimento (e infração ética) evitados em dois minutos, com registro de que a checagem foi feita.*

## Por que usar

- 🚦 **Conflito antes do mérito** — checagem contra clientes, ex-clientes e partes adversas (CED-OAB) registrada como evidência **antes** do primeiro atendimento
- 🪪 **KYC completo** — identidade, capacidade, poderes de representação (PJ), sinais de alerta PLD
- 📂 **Checklist de documentos por causa** — trabalhista, família, consumidor, empresarial: o cliente já sai da reunião sabendo o que trazer
- ✍️ **Formalização em 48h** — contrato de honorários (êxito/fixo/misto/hora) + procuração + termo LGPD prontos para assinatura
- 🔗 **Evidence chain** — quem checou conflito, quando o contrato foi enviado e assinado

## Instalação por modelo de IA

| Plataforma | Como instalar |
|---|---|
| **Claude Code** (recomendado) | `git clone https://github.com/neimaciel/intake-conflitos ~/.claude/skills/intake-conflitos` → invocar com `/intake-conflitos` |
| **Claude.ai / Claude Desktop** | Criar Projeto "Onboarding Completo de Cliente Novo" → colar `SKILL.md` nas instruções → subir `workflows/`, `templates/` e `lib/` como conhecimento |
| **ChatGPT (GPT personalizado)** | Criar GPT → `SKILL.md` em *Instructions* → `workflows/`, `templates/`, `lib/` em *Knowledge* → ativar *Code Interpreter* para cálculos |
| **Gemini (Gem)** | Criar Gem "Onboarding Completo de Cliente Novo" com `SKILL.md` nas instruções + arquivos anexados |
| **Gemini CLI** | Clonar o repo e referenciar o caminho no `GEMINI.md` do projeto |
| **Cursor / Windsurf / Codex CLI** | Clonar no repo do escritório e apontar `.cursor/rules` / `AGENTS.md` para `SKILL.md` |

> Regra de ouro: `SKILL.md` é sempre a **instrução de sistema**; `workflows/`, `templates/` e `lib/`
> são a **base de conhecimento**; `scripts/` (quando houver) só executa em plataformas com runtime.


## Comandos

```
/intake-conflitos conflito <nome/CNPJ>    # checagem de conflito de interesses
/intake-conflitos kyc                     # identificação e capacidade do cliente
/intake-conflitos documentos <tipo>       # checklist por tipo de causa
/intake-conflitos formalizar              # contrato + procuração + LGPD
```

## Aviso — ferramenta de apoio, não substituto

Esta skill instrumenta o advogado; **não** substitui julgamento profissional.
Estratégia processual, decisão de acordo e casos sensíveis são decisão humana —
artefatos que exigem essa decisão saem marcados `STATUS: AGUARDANDO DECISÃO DO ADVOGADO`.
Toda citação legal deve ser conferida na fonte antes do protocolo.

---
**Mantenedor:** [@neimaciel](https://github.com/neimaciel) · Suíte skills-advocacia · MIT
