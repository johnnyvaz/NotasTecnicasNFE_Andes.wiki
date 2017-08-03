# Objetivo
Este programa faz a leitura dos arquivos e cria um insert para as tabelas NCM e UNDMERCSUL

### Explicação de uso do Programa GeraNCM

Existem 3 tipos de arquivos:
1. CSV Nível NCM;
Este arquivo contém os nomes dos capítulos e subcapítulos da tabela de NCM (TIPI).
link: https://www35.receita.fazenda.gov.br/tabaduaneiras-web/private/pages/subItemNcm_listar.jsf
deve-se gerar os arquivos: CapituloNcm.csv, ItemNcm.csv, PosicaoNcm.csv, SubItemNcm.csv, SubPosicao1Ncm.csv, SubPosicao2Ncm.csv
a estrutura desta tabela deve ser da seguinte maneira:

    Código,,Descrição
    01,Animais vivos,
    0101,"Cavalos, asininos e muares, vivos.",


2. CSV NCM Alíquota;
Esta tabela foi disponibilizada no site: http://www.nfe.fazenda.gov.br 
Estrutura do arquivo:
NCM,DESCRIÇÃO,ALÍQUOTA (%)

    1701.12.00,-- De beterraba,5
    1701.13.00,-- Açúcar de cana mencionado na Nota 2 de subposição do presente Capítulo,5
    1701.14.00,-- Outros açúcares de cana,0

3. CSV Unidade Mercosul;
Tabela extraída na nota técnica nfe correspondente
Estrutura

    NCM,Início de vigência da NCM do Siscomex,Fim de vigência da NCM no Siscomex,uTrib para uso em operações de 
    Exportação (Abreviatura),Descrição da uTrib utilizada em operações de Exportação
    01012100,01/01/2016,,UN,Unidade
    01012900,01/01/2016,,UN,Unidade


Desta forma é gerado o arquivo:
https://github.com/AnDesSistemas/NotasTecnicasNFE/blob/master/sql/arquivo-gerado-03-08-2017_09-41.sql

Não deve ser gerado o insert com arquivos faltando pois o sistema faz um delete na tabela ncm pra depois inserir novamente. e se não colocar a alíquota por exemplo, dentro do sistema ficará zerado.