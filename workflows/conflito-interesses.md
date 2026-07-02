# Workflow — Checagem de Conflito de Interesses

> Fundamento: CED-OAB arts. 17-22; EAOAB art. 34, incisos que tipificam patrocínio simultâneo de interesses opostos.

## Passo 1 — Coletar identificadores ANTES de ouvir o caso

- Nome completo / razão social + CPF/CNPJ do potencial cliente
- Nome da(s) parte(s) contrária(s) prováveis
- Sócios/administradores (se PJ) — conflito se esconde atrás do CNPJ

⚠️ **Não deixe o cliente contar detalhes confidenciais ainda.** Se houver conflito, ter ouvido o caso contamina o escritório.

## Passo 2 — Cruzar com a base do escritório

Checar cada identificador contra:
1. **Clientes ativos** — a parte contrária é cliente? Conflito direto (CED art. 17)
2. **Ex-clientes** — o caso novo usa informação obtida no caso antigo? Dever de sigilo permanece (CED art. 19)
3. **Partes adversas históricas** — já litigamos contra o potencial cliente? Avaliar animosidade/estratégia
4. **Sócios e advogados do escritório** — parentesco, sociedade, interesse pessoal (CED art. 20)

## Passo 3 — Classificar e registrar

| Resultado | Ação |
|---|---|
| 🟢 Sem hit | Registrar checagem e seguir para KYC |
| 🟡 Hit indireto (mesmo grupo econômico, ex-cliente sem relação com o caso) | Sócio decide; se aceitar, documentar o porquê de não haver conflito |
| 🔴 Hit direto (parte contrária é cliente/ex-cliente com informação relevante) | **Recusar** + carta de não-contratação; não ouvir mais nada do caso |

Evidência: `{"event":"conflito_checado","payload":{"nome":"<>","resultado":"verde|amarelo|vermelho","fontes":["clientes","ex-clientes","adversos"]}}`

## Passo 4 — Se recusar

Enviar `templates/carta-nao-contratacao.md` em até 24h: deixa claro que **não há** relação advogado-cliente, sem revelar o motivo (sigilo do outro cliente).
