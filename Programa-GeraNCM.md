# Objetivo
Este programa faz a leitura dos arquivos e cria um insert para as tabelas NCM e UNDMERCSUL

# Explicação de uso do Programa GeraNCM

Existem 3 tipos de arquivos:
1. CSV Nível NCM;
Este arquivo contém os nomes dos capítulos e subcapítulos da tabela de NCM (TIPI).
link: https://www35.receita.fazenda.gov.br/tabaduaneiras-web/private/pages/subItemNcm_listar.jsf
deve-se gerar os arquivos: CapituloNcm.csv, ItemNcm.csv, PosicaoNcm.csv, SubItemNcm.csv, SubPosicao1Ncm.csv, SubPosicao2Ncm.csv
a estrutura desta tabela deve ser da seguinte maneira:
<code>
Código,,Descrição
01,Animais vivos,
0101,"Cavalos, asininos e muares, vivos.",
</code>
2. CSV NCM Alíquota;

3. CSV Unidade Mercosul;

