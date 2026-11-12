# Radar Renda Fixa

Newsletter diária de renda fixa, enviada por e-mail às 10h (horário de Brasília) por uma tarefa agendada do Claude.

## Arquivos

- `email-template.html`: layout do e-mail. É a edição de 12/11/2026 já preenchida e serve de modelo para as próximas. Usa tabelas e estilos inline para funcionar no Gmail, com ajustes para celular.
- `radar-renda-fixa.html`: edição web interativa, com simulador (valor, prazo, CDI e IPCA), ranking com filtros, curva do Tesouro, histórico e radar de risco. Publicada em https://claude.ai/artifact/WPVAhRUSFYz42SSUbNnU1x
  - Os dados de cada edição ficam só no bloco `<script type="application/json" id="radar-data">`. Para atualizar, troque esse JSON e publique de novo no mesmo endereço.
  - O campo `history` acumula uma linha por edição e alimenta os gráficos de histórico.

## Rotina diária

1. Pesquisar o cenário (Selic, CDI, IPCA, Focus, Copom, Tesouro) e as ofertas por banco e corretora.
2. Atualizar o JSON de `radar-renda-fixa.html`, acrescentando o dia em `history`, e republicar o artifact.
3. Montar o e-mail a partir de `email-template.html`, com os números do dia, e enviar.
