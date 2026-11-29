# S3 — Parametrização e percurso numérico

Este suplemento preserva o dicionário integral dos 42 parâmetros numéricos dos
três modelos comparados nos ensaios principais e um percurso rastreável do perfil
de ensaio de 8 anos do Flexy Beast.

O percurso inclui os parâmetros aplicados, os cálculos derivados e três malhas
3MF. Corresponde ao estado usado nos ensaios principais; as alterações posteriores
encontram-se descritas no Anexo C e não devem ser projectadas retroactivamente
sobre estes ficheiros.

## Como consultar os ficheiros

Os caminhos seguintes são relativos à pasta deste suplemento. As descrições
identificam a função de cada ficheiro e a sua relação com os restantes. Os
Markdown são as fontes editáveis locais; os documentos homónimos ODT e PDF
são derivados dessas fontes. Nos ZIP de entrega, o PDF substitui o Markdown,
sem excluir os dados de apoio.

### descricao_do_suplemento_3.md

Documento de apresentação e inventário deste suplemento. Explica o conteúdo, a função dos ficheiros e os limites de interpretação. As versões descricao_do_suplemento_3.odt e .pdf são, respetivamente, a representação editável e a versão de leitura geradas a partir deste Markdown.

### dicionario_parametros.csv

Dicionário de 42 parâmetros numéricos dos três modelos. Cada linha identifica modelo, parâmetro, grupo, unidade, valor inicial, mínimo, máximo, passo, rótulo em português, descrição, função e eventual exclusão da intervenção da IA. Define o significado e o domínio dos parâmetros do estado arquivado; não corresponde necessariamente a versões posteriores da aplicação.

### percurso_flexy_beast_8_anos/middle_base.3mf

Malha 3MF do segmento proximal do dedo médio do mesmo percurso. Deve ser examinada com middle_tip.3mf e com os parâmetros e cálculos registados, preservando a relação entre os dois segmentos.

### percurso_flexy_beast_8_anos/middle_tip.3mf

Malha 3MF do segmento distal do dedo médio do percurso de 8 anos. Complementa middle_base.3mf e permite verificar a geometria produzida para a extremidade do dedo.

### percurso_flexy_beast_8_anos/palm.3mf

Malha 3MF da palma resultante do percurso do perfil de 8 anos. Permite inspecionar a geometria e confrontá-la com as métricas de trace.json. É uma malha de exemplo, não um projeto de impressão validado para um utilizador.

### percurso_flexy_beast_8_anos/params.json

Entrada do percurso de ensaio do Flexy Beast para o perfil de 8 anos: modelo, perfil, associação antropométrica e sugestões de parâmetros. Deve ser lido antes de trace.json, que explicita a aplicação e os cálculos derivados.

### percurso_flexy_beast_8_anos/trace.json

Rasto técnico que liga o perfil aos valores aplicados e às malhas: versão, commit, data da execução arquivada, limites, cálculos OpenSCAD, métricas geométricas e SHA-256 de params.json. Inclui o limite de interpretação, permitindo distinguir a reprodução do ensaio de uma prescrição individual.

