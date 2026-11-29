# S2 — Avaliação técnica da plataforma

Este suplemento reúne o protocolo geral, a matriz de casos e as evidências
seleccionadas das campanhas de repetição, recuperação e acessibilidade. Inclui os
metadados com datas, comandos e identificadores técnicos mencionados no Capítulo
8, bem como os resultados estruturados necessários à leitura do Anexo B.

A subpasta `avaliacao_ia_antropometrica/` conserva os pedidos, metadados e
resultados que sustentam os cenários apresentados na Secção 8.2. A grelha manual
de acessibilidade tem uma fonte Markdown e uma representação DOCX arquivada,
correspondendo às evidências ANNEX-B-014 e ANNEX-B-015. A entrega inclui também
a conversão PDF da fonte Markdown.

Foram excluídos modelos de relatório por preencher, resultados agregados do
executor que duplicavam os ficheiros seleccionados e estados intermédios sem
utilização directa no manuscrito. Não são incluídas credenciais ou chaves de API.

## Como consultar os ficheiros

Os caminhos seguintes são relativos à pasta deste suplemento. As descrições
identificam a função de cada ficheiro e a sua relação com os restantes. Os
Markdown são as fontes editáveis locais; os documentos homónimos ODT e PDF
são derivados dessas fontes. Nos ZIP de entrega, o PDF substitui o Markdown,
sem excluir os dados de apoio.

### avaliacao_ia_antropometrica/ai_anthropometric_validation.md

Relatório de validação do dimensionamento antropométrico assistido por IA. Explica os cenários, a interpretação dos resultados e os limites da passagem de uma descrição do utilizador para parâmetros e geometria. Remete para os relatórios por modelo e para a avaliação dos pedidos formulados pelo utilizador. As versões e os resultados são os da campanha arquivada; consultar o PDF homónimo no pacote.

### avaliacao_ia_antropometrica/flexy-beast-ai-sim/flexy-beast_ai-sizing-dimensional-report_2026-06-28.md

Relatório dimensional do Flexy Beast na campanha de 28/06/2026. Interpreta os perfis, parâmetros e medições dos JSON da mesma pasta e a passagem do dimensionamento por IA à exportação de malhas. Deve ser consultado com esses dados de apoio; o PDF homónimo conserva o relatório no ZIP.

### avaliacao_ia_antropometrica/flexy-beast-ai-sim/measurements.json

Medições geométricas das malhas exportadas do Flexy Beast e da referência utilizada. Serve para confrontar os parâmetros aplicados com as dimensões efetivamente produzidas; não contém medições clínicas de utilizadores nem medições físicas das peças impressas.

### avaliacao_ia_antropometrica/flexy-beast-ai-sim/run-metadata.json

Metadados das execuções de dimensionamento do Flexy Beast: perfis, pedidos e respostas arquivados, parâmetros, peças exportadas, valores predefinidos e ficheiro de referência. Permite reconstruir as condições da comparação descrita no relatório da pasta.

### avaliacao_ia_antropometrica/paraglider-ai-sim/measurements.json

Medições geométricas das malhas exportadas do Paraglider Hand e da referência utilizada. Serve para confrontar os parâmetros aplicados com as dimensões efetivamente produzidas; não contém medições clínicas de utilizadores nem medições físicas das peças impressas.

### avaliacao_ia_antropometrica/paraglider-ai-sim/paraglider-hand_ai-sizing-dimensional-report_2026-06-28.md

Relatório dimensional do Paraglider Hand na campanha de 28/06/2026. Interpreta os perfis, parâmetros e medições dos JSON da mesma pasta e a passagem do dimensionamento por IA à exportação de malhas. Deve ser consultado com esses dados de apoio; o PDF homónimo conserva o relatório no ZIP.

### avaliacao_ia_antropometrica/paraglider-ai-sim/run-metadata.json

Metadados das execuções de dimensionamento do Paraglider Hand: perfis, pedidos e respostas arquivados, parâmetros, peças exportadas, valores predefinidos e ficheiro de referência. Permite reconstruir as condições da comparação descrita no relatório da pasta.

### avaliacao_ia_antropometrica/phoenix-ai-sim/measurements.json

Medições geométricas das malhas exportadas do UnLimbited Phoenix e da referência utilizada. Serve para confrontar os parâmetros aplicados com as dimensões efetivamente produzidas; não contém medições clínicas de utilizadores nem medições físicas das peças impressas.

### avaliacao_ia_antropometrica/phoenix-ai-sim/run-metadata.json

Metadados das execuções de dimensionamento do UnLimbited Phoenix: perfis, pedidos e respostas arquivados, parâmetros, peças exportadas, valores predefinidos e ficheiro de referência. Permite reconstruir as condições da comparação descrita no relatório da pasta.

### avaliacao_ia_antropometrica/phoenix-ai-sim/unlimbited-phoenix-hand_ai-sizing-dimensional-report_2026-06-28.md

Relatório dimensional do UnLimbited Phoenix na campanha de 28/06/2026. Interpreta os perfis, parâmetros e medições dos JSON da mesma pasta e a passagem do dimensionamento por IA à exportação de malhas. Deve ser consultado com esses dados de apoio; o PDF homónimo conserva o relatório no ZIP.

### avaliacao_ia_antropometrica/ucd-ai-sim/test1-2_ai-results.json

Conjunto das 15 respostas correspondentes aos pedidos T1 e T2. Regista o grupo antropométrico associado, os indícios extraídos, os parâmetros sugeridos, erros e verificações de intervalos e plausibilidade. Estes indicadores técnicos não demonstram adequação anatómica individual.

### avaliacao_ia_antropometrica/ucd-ai-sim/test1-2_inputs.json

Conjunto de 15 pedidos de entrada para os testes T1 e T2, com identificador, modelo, texto e expectativas. Permite verificar o que foi pedido antes de interpretar as respostas. Cruzar os identificadores com test1-2_ai-results.json.

### avaliacao_ia_antropometrica/ucd-ai-sim/test2_handedness-reproducibility.json

Conjunto de 12 execuções sobre lateralidade e repetição. Conserva o pedido, as sugestões, as expectativas e as verificações, permitindo comparar a resposta para mão esquerda ou direita e a estabilidade das repetições.

### avaliacao_ia_antropometrica/ucd-ai-sim/ucd-ai-sizing-evaluation_2026-06-29.md

Relatório interpretativo dos ensaios de pedidos realistas, lateralidade e reprodutibilidade. Relaciona as entradas e respostas dos três JSON desta pasta e explicita os limites observados. O PDF homónimo integra o pacote de entrega.

### descricao_do_suplemento_2.md

Documento de apresentação e inventário deste suplemento. Explica o conteúdo, a função dos ficheiros e os limites de interpretação. As versões descricao_do_suplemento_2.odt e .pdf são, respetivamente, a representação editável e a versão de leitura geradas a partir deste Markdown.

### evidencias/acessibilidade/metadados_local.json

Registo de contexto da campanha automática local (ANNEX-B-009): início e fim, fuso horário, executor, versão e commit da plataforma, estado da árvore de trabalho, URL ensaiado, ambiente técnico, ferramentas, navegador, comandos, identificadores dos testes e desvios ao protocolo. Documenta uma execução sobre http://localhost:3100, com base de dados sintética isolada. Os campos sobre IA registam a configuração da execução; os indicadores de presença de chaves não contêm as chaves. Deve acompanhar resultados_automaticos_local.json. Não contém, por si só, os resultados ou uma certificação de conformidade.

### evidencias/acessibilidade/metadados_publico.json

Registo de contexto da campanha sobre a página pública (ANNEX-B-012), com datas, URL, ambiente, comandos e casos executados. Permite distinguir a avaliação pública da instância local. Deve ser lido com resultados_automaticos_publico.json; os ambientes não são permutáveis.

### evidencias/acessibilidade/resultados_automaticos_local.json

Síntese das verificações automáticas locais (ANNEX-B-010), organizada por estados da interface, etiquetas de critérios axe e total de violações detetadas. Consultar em conjunto com os metadados locais e com a grelha manual. A ausência de violações automáticas não comprova cumprimento integral das WCAG.

### evidencias/acessibilidade/resultados_automaticos_publico.json

Resultado automático da página pública (ANNEX-B-013), com URL ensaiado, modo, critérios aplicados, violações, verificações aprovadas e verificações incompletas. Delimita a página e o estado observados e complementa, sem substituir, a avaliação manual.

### evidencias/acessibilidade/verificacao_manual_wcag_2_2.docx

Representação Word arquivada da grelha manual (ANNEX-B-015). É conservada como documento editável de apoio. O novo PDF é gerado a partir do Markdown homónimo; a presença das duas representações não demonstra identidade binária ou atualização simultânea.

### evidencias/acessibilidade/verificacao_manual_wcag_2_2.md

Grelha preenchida de verificação manual WCAG 2.2, nível AA (ANNEX-B-014), com os critérios e as observações documentadas. Complementa os testes automáticos nos aspetos que exigem inspeção humana. O PDF homónimo é a versão de consulta incluída no ZIP.

### evidencias/repeticao/REP-DET-001.json

Resultado da repetição do modelo Flexy Beast (ANNEX-B-002). Conserva parâmetros pedidos e aplicados, execuções, checksums, métricas, comparações e veredicto. Foram pedidas 10 execuções e concluídas 7; o veredicto arquivado é inconclusivo. A tolerância geométrica é 0,05 mm. A comparação geométrica deve ser distinguida da identidade binária e da conclusão de toda a campanha.

### evidencias/repeticao/REP-DET-002.json

Resultado da repetição do modelo Paraglider Hand (ANNEX-B-003). Conserva parâmetros pedidos e aplicados, execuções, checksums, métricas, comparações e veredicto. Foram pedidas 10 execuções e concluídas 5; o veredicto arquivado é inconclusivo. A tolerância geométrica é 0,05 mm. A comparação geométrica deve ser distinguida da identidade binária e da conclusão de toda a campanha.

### evidencias/repeticao/REP-DET-003.json

Resultado da repetição do modelo UnLimbited Phoenix (ANNEX-B-004). Conserva parâmetros pedidos e aplicados, execuções, checksums, métricas, comparações e veredicto. Foram pedidas 10 execuções e concluídas 5; o veredicto arquivado é inconclusivo. A tolerância geométrica é 0,05 mm. A comparação geométrica deve ser distinguida da identidade binária e da conclusão de toda a campanha.

### evidencias/repeticao/comparacao_navegadores.json

Comparação das execuções entre navegadores (ANNEX-B-005), com navegador de referência, tolerância e resultados por navegador. Permite distinguir a equivalência geométrica da igualdade binária dos ficheiros exportados.

### evidencias/repeticao/metadados.json

Contexto da campanha de repetição (ANNEX-B-001): datas, configuração, ferramentas, comandos e identificadores. Deve acompanhar os três casos REP-DET e a comparação entre navegadores para situar os resultados na versão efetivamente ensaiada.

### evidencias/robustez/metadados.json

Contexto da campanha de robustez (ANNEX-B-006), incluindo o comando e os identificadores executados. Deve acompanhar os resultados da API e da interface, permitindo delimitar as condições em que a recuperação foi observada.

### evidencias/robustez/resultados_api.json

Resultados por caso dos pedidos diretos à API (ANNEX-B-007). Documenta as respostas aos cenários de robustez ensaiados; a leitura deve ser cruzada com o procedimento e o resultado esperado da matriz.

### evidencias/robustez/resultados_interface.json

Resultados por caso da recuperação na interface (ANNEX-B-008). Complementa os ensaios diretos da API ao registar o comportamento observado pela via da interface; não representa uma avaliação de todos os erros possíveis.

### matriz_casos_teste.csv

Matriz de 33 casos, com identificador, família, requisito, pré-condições, procedimento resumido, resultado esperado, evidência e estado. Liga cada ensaio às condições de aceitação e ao registo que o documenta. O estado deve ser consultado individualmente, sem assumir que todos os casos foram aprovados.

### protocolo_geral.md

Define o âmbito da avaliação técnica, as famílias de ensaios, as condições de execução e os critérios de interpretação. Serve de ponto de partida para ler a matriz e as evidências; um procedimento previsto no protocolo não significa, por si só, que tenha sido concluído. No pacote de entrega, consultar protocolo_geral.pdf.

