# S1 — Dados antropométricos

Este suplemento contém os três CSV usados na preparação da base antropométrica
local da plataforma: a fonte ANSUR completa, o subconjunto da mão e do membro
superior e a compilação multipopulacional da mão.

Os três ficheiros são mantidos porque o manuscrito distingue as linhas de origem
dos perfis agregados posteriormente pela aplicação. Os programas que os geraram
permanecem na área de trabalho do projeto, mas não são necessários para consultar
ou verificar os dados entregues e, por isso, não integram este pacote mínimo.

## Revisão dos metadados

Em `multi_population_hand.csv`, foram corrigidas apenas as referências do campo
`source_citation` em 852 linhas DINED: 528 de `kima1993`, 210 de `geron1998` e
114 de `dined2004`. Cada linha identifica a Delft University of Technology,
a base DINED e o conjunto correspondente. A data de consulta adotada é
02/05/2026, documentada pela captura local e pelo histórico de integração
dos conjuntos.

Referência: Delft University of Technology. (s.d.). *DINED: 1D anthropometric
database* [Base de dados]. Consultado em 2 de maio de 2026, em
https://dined.io.tudelft.nl/en/database/tool

Foram preservados a ordem e as 1.790 linhas, bem como todos os restantes campos,
incluindo valores, unidades, grupos etários e dimensões das amostras. Os dois
CSV ANSUR permanecem inalterados. A versão histórica e o respetivo gerador
continuam em `componentes/anexos/dados_antropometricos_v14.67.0/`; o CSV e o
gerador revistos encontram-se em
`componentes/anexos/dados_antropometricos_metadados_2026_10_05/`, no repositório
da dissertação. O manifesto identifica a origem efetiva de cada ficheiro.

## Como consultar os ficheiros

Os caminhos seguintes são relativos à pasta deste suplemento. As descrições
identificam a função de cada ficheiro e a sua relação com os restantes. Os
Markdown são as fontes editáveis locais; os documentos homónimos ODT e PDF
são derivados dessas fontes. Nos ZIP de entrega, o PDF substitui o Markdown,
sem excluir os dados de apoio.

### ansur_1988_complete.csv

Tabela de extração local do levantamento ANSUR de 1988, com 2.726 linhas de estatísticas relativas a 47 medidas corporais. Cada linha identifica a medida, a população, o sexo, a dimensão da amostra, o tipo de estatística ou percentil e os valores em centímetros, milímetros e polegadas. Os campos source_document, source_page e source_citation permitem recuar à fonte de extração; data_quality_note conserva ressalvas. «Complete» designa a extração local entregue, não os microdados individuais de todo o levantamento. Os valores não são 2.726 participantes. A citação histórica do relatório intercalar permanece nos CSV; não foi reescrita nesta descrição.

### ansur_1988_hand_arm.csv

Subconjunto da mesma extração ANSUR, com 696 linhas e 12 medidas da mão e do membro superior. Conserva a estrutura e os campos de proveniência do ficheiro completo, permitindo consultar as medidas pertinentes para a parametrização sem percorrer as restantes regiões corporais. Deve ser lido em articulação com ansur_1988_complete.csv; não representa uma nova amostra nem um levantamento independente.

### descricao_do_suplemento_1.md

Documento de apresentação e inventário deste suplemento. Explica o conteúdo, a função dos ficheiros e os limites de interpretação. As versões descricao_do_suplemento_1.odt e .pdf são, respetivamente, a representação editável e a versão de leitura geradas a partir deste Markdown.

### multi_population_hand.csv

Compilação com 1.790 linhas de medidas da mão de diferentes populações e fontes. Acrescenta a caracterização por grupo etário e a nota sobre o método de medição, além da população, sexo, estatística, percentil, unidades e proveniência. É a base para comparar e selecionar perfis antropométricos; as linhas não são observações individuais nem devem ser somadas como participantes. Inclui 852 linhas dos conjuntos DINED kima1993, geron1998 e dined2004, identificados individualmente no campo source_citation. A consulta original indicada é 02/05/2026. A heterogeneidade das populações, idades e métodos deve ser considerada na comparação.

