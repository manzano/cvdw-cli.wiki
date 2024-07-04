Nesse página vamos mostrar como extrair informações do banco de dados de produção do CV para o banco do CVDW-CLI.
Com isso podemos economizar algumas horas de carga inicial.

Esses códigos foram testados no Mysql.

## Preparação

Para iniciar, solicite um backup do banco ao time de suporte do CV, com o backup em mão, crie uma database com o nome da incorporadora.
Vamos usar em nosso em @source_db.

Depois crie uma base de dados para o CVDW-CLI no mesmo servidor, vamos chamar ele de @target_db.
Execute o comando de criar tabelas do CVDW-CLI.

Com o backup importado e com as tabelas do cvdw-cli criadas, vamos executar os SQLs abaixo;

## Tabela: leads_interacao

`SET @source_db = 'nome_da_incorporadora';
SET @target_db = 'cvdw_cli';

SET @truncate = CONCAT('TRUNCATE TABLE ', @target_db, '.leads_historico_situacoes');
PREPARE stmt FROM @truncate;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;

SET @query = CONCAT('
INSERT INTO ', @target_db, '.leads_historico_situacoes (
    referencia,
    referencia_data,
    ativo,
    idlead,
    data_cad,
    de,
    para,
    de_nome,
    para_nome,
    telefone,
    idusuario
)
SELECT
    lh.idhistorico as referencia,
    lh.data_cad as referencia_data,
    ''S'' as ativo,
    lh.idlead,
    lh.data_cad,
    lh.de,
    lh.para,
    '''' as de_nome,
    '''' as para_nome,
    l.telefone,
    lh.idusuario
FROM
    ', @source_db, '.leads_historicos lh
INNER JOIN ', @source_db, '.leads l ON lh.idlead = l.idlead
LEFT JOIN ', @source_db, '.motivos_cancelamento_lead mcl ON l.idmotivo_cancelamento = mcl.idmotivo AND mcl.ativo = ''S''
WHERE
    (lh.coluna = ''idsituacao'')
    AND (lh.tabela = ''leads'')
ORDER BY
    referencia_data ASC
ON DUPLICATE KEY UPDATE
    referencia_data = VALUES(referencia_data),
    ativo = VALUES(ativo),
    idlead = VALUES(idlead),
    data_cad = VALUES(data_cad),
    de = VALUES(de),
    para = VALUES(para),
    de_nome = VALUES(de_nome),
    para_nome = VALUES(para_nome),
    telefone = VALUES(telefone),
    idusuario = VALUES(idusuario);');

PREPARE stmt FROM @query;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
`