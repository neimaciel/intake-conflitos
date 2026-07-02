# Workflow — Formalização em 48h

> SLA interno: da decisão de aceitar o caso até o envio do kit de contratação, **máximo 48h**.

## Kit de contratação (3 peças, sempre juntas)

1. **Contrato de honorários** — `templates/contrato-honorarios.md`
   - Modalidade: fixo · êxito · misto · por hora — definir ANTES com o sócio
   - Cláusulas obrigatórias: escopo exato (instâncias incluídas?), honorários de sucumbência pertencem ao advogado (EAOAB art. 23), despesas reembolsáveis, forma de reajuste, rescisão e honorários proporcionais
2. **Procuração** ad judicia et extra — poderes especiais expressos quando necessários (receber citação, confessar, transigir, firmar compromisso, dar quitação — CPC art. 105)
3. **Termo LGPD** — base legal (execução de contrato, art. 7º, V LGPD), finalidade, compartilhamento (tribunais, peritos), prazo de guarda pós-caso

## Fluxo

1. Sócio aprova aceite + modalidade de honorários → registrar (`event:"caso_aceito"`)
2. Preencher kit (placeholders `{{...}}`) → revisão de 5 min por segundo olhar
3. Enviar para assinatura (eletrônica de preferência) → `event:"contrato_enviado"`
4. Assinado → `event:"contrato_assinado"` → abrir pasta do caso + entrada no `prazo-sentinel` se já houver prazo correndo
5. **72h sem assinatura** → follow-up; **7 dias** → sócio decide se mantém a proposta

## Urgência (prazo correndo antes do contrato)

Atuação de urgência exige: pedido do cliente por escrito (mensagem serve) + kit enviado em paralelo + regularização em 48h. Registrar tudo.
