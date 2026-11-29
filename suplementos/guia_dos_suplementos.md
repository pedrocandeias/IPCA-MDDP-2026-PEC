# Suplementos da dissertação

Este directório constitui o pacote de material suplementar entregue com a
dissertação. Reúne apenas os ficheiros necessários para consultar e auditar os
dados e resultados mencionados no manuscrito.

| Identificador | Suplemento | Conteúdo principal |
|---|---|---|
| S1 | Dados antropométricos | Três conjuntos CSV usados para estruturar a base local |
| S2 | Avaliação técnica da plataforma | Protocolos, metadados e resultados seleccionados das campanhas técnicas e da avaliação da IA |
| S3 | Parametrização e percurso numérico | Dicionário integral de 42 parâmetros e exemplo rastreável entre perfil, cálculos e malhas |
| S4 | Preparação para impressão e protótipos | Projetos 3MF, resultados das Séries A e B, geometria, medições, montagem e fotografias originais |

## Consulta

- `manifesto_ficheiros.csv` identifica o suplemento, o caminho entregue, a
  origem e a função de cada ficheiro.
- Cada subpasta inclui um ficheiro `descricao_do_suplemento_*.md` que delimita o
  respetivo conteúdo, explica individualmente os ficheiros e a sua interpretação.
  As versões ODT e PDF homónimas são geradas a partir desse texto.

## Preparação dos pacotes de entrega

Na raiz do repositório, executar:

```bash
python3 tools/pdfs/deploy_supplements.py
```

O comando requer Python 3, Pandoc e LibreOffice. Converte os Markdown das quatro
pastas oficiais em ODT e PDF, incluindo os protocolos e relatórios das subpastas,
e coloca quatro ZIP em `suplementos/distribuicao/`. Em cada ZIP, os PDF substituem
os Markdown; os ODT, o DOCX já existente e os restantes dados e evidências são
incluídos. Os `.md` mantêm-se na área de trabalho e são excluídos da entrega.
As ligações entre documentos Markdown passam a apontar para os PDF correspondentes
nas versões exportadas. As conversões são representações das fontes, sem revisão
dos resultados históricos que estas contêm.

Cada ZIP conserva a pasta e as subpastas do respetivo suplemento e inclui
`SHA256SUMS` para conferir a integridade dos ficheiros extraídos. O
`manifesto_deploy.json` regista os hashes das fontes, conversões e pacotes. O
manifesto CSV da área de trabalho também é atualizado com os ficheiros derivados.

Para gerar apenas ODT e PDF, usar `--render-only`. A opção `--output CAMINHO`
permite escolher a pasta de entrega. O programa trabalha sobre as quatro pastas
oficiais; a cópia `04_preparacao_impressao_prototipos (2)` e os ZIP antigos na raiz
de `suplementos/` ficam preservados e não entram nos pacotes atuais. Os ZIP de
`distribuicao/` são os resultados deste procedimento.

O gerador antigo `tools/pdfs/build_supplements_package.py` destina-se à montagem
inicial e recusa substituir uma pasta já existente, para preservar as descrições
e evidências posteriormente revistas.

## Critério de selecção

Não foram incluídos os DOCX/PDF autónomos dos anexos, modelos de relatório por
preencher, folhas vazias, tabelas preliminares substituídas, programas auxiliares
de geração, ficheiros temporários ou representações duplicadas. Nas campanhas da
plataforma conservaram-se os metadados e os resultados estruturados que sustentam
as afirmações do manuscrito; foram omitidos agregados internos e estados
intermédios redundantes. Na preparação para impressão conservaram-se os quatro
projetos com parâmetros próprios, os resultados completos em CSV e as fotografias
originais, sem duplicar as 116 exportações individuais já resumidas nos registos.

Os suplementos documentam o processo técnico realizado. Não demonstram adequação
clínica, conforto, segurança, durabilidade ou eficácia protésica.
