# Objetivo
Este programa faz a leitura dos arquivos e cria um insert para as tabelas NCM e UNDMERCSUL

# Explicação de uso do Programa GeraNCM

Existem 3 tipos de arquivos:
1. CSV Nível NCM;
Este arquivo contém os nomes dos capítulos e subcapítulos da tabela de NCM (TIPI).
link: https://www35.receita.fazenda.gov.br/tabaduaneiras-web/private/pages/subItemNcm_listar.jsf
deve-se gerar os arquivos: CapituloNcm.csv, ItemNcm.csv, PosicaoNcm.csv, SubItemNcm.csv, SubPosicao1Ncm.csv, SubPosicao2Ncm.csv
a estrutura desta tabela deve ser da seguinte maneira:
---
Código,,Descrição
01,Animais vivos,
0101,"Cavalos, asininos e muares, vivos.",
---

2. CSV NCM Alíquota;
Esta tabela foi disponibilizada no site: http://www.nfe.fazenda.gov.br 
Estrutura do arquivo:
---
1701.12.00,-- De beterraba,5
1701.13.00,-- Açúcar de cana mencionado na Nota 2 de subposição do presente Capítulo,5
1701.14.00,-- Outros açúcares de cana,0
1701.9,- Outros:,
1701.91.00,-- Adicionados de aromatizantes ou de corantes,5
1701.99.00,-- Outros,0
---


3. CSV Unidade Mercosul;

