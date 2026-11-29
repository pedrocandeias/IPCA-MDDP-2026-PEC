# Suplemento 1 — revisão dos metadados DINED

Revisão de 05/10/2026, derivada de `../dados_antropometricos_v14.67.0/`.
A versão histórica, proveniente do commit `bcef0db` da plataforma e regenerada
em 13/07/2026, permanece integralmente preservada. Esta revisão corrige a
proveniência bibliográfica; não constitui uma nova recolha de dados nem uma
alteração dos resultados da plataforma.

## Alteração

O gerador revisto altera apenas as três constantes que preenchem
`source_citation` para os conjuntos DINED. O CSV conserva as 1.790 linhas,
a ordem original, o cabeçalho e todos os restantes campos.

| Conjunto | Linhas corrigidas | Identificação |
|---|---:|---|
| `kima1993` | 528 | Crianças dos Países Baixos |
| `geron1998` | 210 | Pessoas idosas dos Países Baixos |
| `dined2004` | 114 | Adultos dos Países Baixos |

Cada referência segue esta estrutura, com o identificador correspondente:

> Delft University of Technology. (s.d.). DINED: 1D anthropometric database [Base de dados]. Conjunto: kima1993. Consultado em 2 de maio de 2026, em https://dined.io.tudelft.nl/en/database/tool

A data de consulta adotada é 02/05/2026: a captura original
`material/dadosantropometricos-dined.txt` foi criada e guardada nesse dia,
e o histórico de integração dos três conjuntos regista a mesma data
(`tools/mendeley-tools/CHANGELOG.md`, versão 0.3.5). Esta atribuição baseia-se
nesses dois registos locais; 05/10/2026 é a data da revisão bibliográfica. Os identificadores distinguem conjuntos;
não são usados como anos de publicação da base institucional.

## Regeneração

Executar a partir desta pasta:

```bash
python3 generate_multi_population_hand_csv.py
sha256sum -c SHA256SUMS
```

`SHA256SUMS` identifica o gerador revisto e o CSV resultante. A comparação com
o original confirmou alterações exclusivamente em `source_citation` nas
852 linhas indicadas. As outras 938 linhas são idênticas, assim como os
16 restantes campos de todas as linhas.

## Distribuição e rastreabilidade

O empacotador `tools/pdfs/build_supplements_package.py` usa este CSV para
`suplementos/01_dados_antropometricos/multi_population_hand.csv`; os dois CSV
ANSUR continuam a provir da pasta histórica. A entrega inclui a descrição
da revisão, e `suplementos/manifesto_ficheiros.csv` identifica a nova origem
do CSV multipopulacional.

O pacote `suplementos/a30759_suplemento_01_dados_antropometricos.zip` foi
atualizado e o conteúdo de cada entrada foi comparado com a pasta distribuída.
O gerador permanece na área de trabalho, fora do pacote mínimo de entrega.

A justificação das fontes e a validação detalhada constam de
`docs/revisoes/bibliografia/resolvido/dined_2026_10_05/README.md` e de
`suplemento_validacao.json` nessa pasta. A cópia de segurança anterior à
correção está identificada em `suplemento_estado_inicial.json`.
