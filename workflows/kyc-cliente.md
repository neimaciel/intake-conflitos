# Workflow — KYC do Cliente

## Pessoa física
1. Documento com foto + CPF (validar dígitos)
2. Comprovante de residência (define foro e comarca de atuação)
3. Capacidade civil: menor ou incapaz → representação/assistência (CC art. 1.634, 1.747) antes de qualquer contrato
4. Estado civil (impacta poderes para transigir sobre imóveis — CC art. 1.647)

## Pessoa jurídica
1. Cartão CNPJ + contrato social/estatuto **consolidado e atualizado** (junta comercial)
2. **Quem assina?** — cláusula de administração: assinatura isolada × conjunta; procuração com poderes específicos se for procurador
3. Certidão simplificada da junta (< 90 dias) para confirmar administradores vigentes
4. Grupo econômico: mapear controladas/coligadas (alimenta a checagem de conflito futura)

## Sinais de alerta (PLD / risco reputacional)
- Pagamento antecipado em espécie acima do usual · urgência incompatível com o caso · terceiro pagando sem relação clara · objeto social incompatível com a operação
- Qualquer sinal → **parar e subir ao sócio** antes de contratar

Evidência: `{"event":"kyc_ok","payload":{"tipo":"pf|pj","docs":["..."],"alertas":[]}}`
