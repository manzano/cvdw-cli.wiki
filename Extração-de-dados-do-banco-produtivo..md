
# Extraindo Informações do Banco de Dados de Produção para o CVDW-CLI

Nesta página, vamos mostrar como extrair informações do banco de dados de produção do CV para o banco do CVDW-CLI. Esse processo pode economizar várias horas de carga inicial.

Os códigos apresentados foram testados no MySQL.

## Preparação

### 1. Solicitar Backup do Banco de Dados

Primeiramente, solicite um backup do banco de dados ao time de suporte do CV. Com o backup em mãos, siga os passos abaixo.

### 2. Criar Bases de Dados

1. **Criação do Banco de Dados da Incorporadora**

   Crie uma database com o nome da incorporadora. Para efeitos deste guia, vamos chamar este banco de `@source_db`.

2. **Criação do Banco de Dados CVDW-CLI**

   Crie uma base de dados para o CVDW-CLI no mesmo servidor. Vamos chamá-la de `@target_db`.

   ```sql
   SET @source_db = 'nome_da_incorporadora';
   SET @target_db = 'cvdw_cli';
   ```

3. **Execução do Script de Criação de Tabelas do CVDW-CLI**

   Execute o comando de criação de tabelas do CVDW-CLI no banco de dados `@target_db`.

### 3. Importar Backup e Criar Tabelas

Com o backup importado e as tabelas do CVDW-CLI criadas, estamos prontos para executar os SQLs abaixo.

## Tabela: leads_historico_situacoes

### Limpar Dados Existentes

Antes de inserir novos dados, vamos truncar a tabela `leads_historico_situacoes` no banco de dados `@target_db` para garantir que não haja dados antigos conflitando.

```sql
SET @truncate = CONCAT('TRUNCATE TABLE ', @target_db, '.leads_historico_situacoes');
PREPARE stmt FROM @truncate;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

### Inserir Novos Dados

Agora, vamos inserir os dados na tabela `leads_historico_situacoes` a partir do banco de dados `@source_db`.

```sql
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
    lh.idhistorico AS referencia,
    lh.data_cad AS referencia_data,
    ''S'' AS ativo,
    lh.idlead,
    lh.data_cad,
    lh.de,
    lh.para,
    '''' AS de_nome,
    '''' AS para_nome,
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
```

## Tabela: leads_infos

### Limpar Dados Existentes

Antes de inserir novos dados, vamos truncar a tabela `leads_infos` no banco de dados `@target_db` para garantir que não haja dados antigos conflitando.

```sql
SET @truncate = CONCAT('TRUNCATE TABLE ', @target_db, '.leads_infos');
PREPARE stmt FROM @truncate;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

### Inserir Novos Dados

Agora, vamos inserir os dados na tabela `leads_infos` a partir do banco de dados `@source_db`.

```sql
SET @query = CONCAT('
INSERT INTO ', @target_db, '.leads_infos (
    referencia,
    referencia_data,
    ativo,
    idlead,
    data_ultima_alteracao,
    tags,
    origens,
    conversoes,
    responsavel
)
SELECT
    l.idlead as referencia,
    IF(l.data_ultima_alteracao > l.data_cad, l.data_ultima_alteracao, l.data_cad) as referencia_data,
    l.ativo,
    l.idlead,
    l.data_ultima_alteracao,
    GROUP_CONCAT(DISTINCT(t.tag) SEPARATOR '', '') AS tags,
    CONCAT(l.origem, ''; '', l.origem_ultimo) AS origens,
    GROUP_CONCAT(DISTINCT(lc.origem) separator ''; '') AS conversoes,
    CASE
        WHEN l.idcorretor IS NOT NULL THEN c.nome
        WHEN l.idusuario IS NOT NULL THEN u.nome
        WHEN l.idimobiliaria IS NOT NULL THEN i.nome
        ELSE ''''
    END AS responsavel
FROM
    ', @source_db, '.leads l FORCE INDEX (idx_ativo_data_cad_data_ultima_alteracao)
LEFT JOIN ', @source_db, '.lead_tags lt ON lt.idlead = l.idlead
LEFT JOIN ', @source_db, '.tags t ON t.idtag = lt.idtag
LEFT JOIN ', @source_db, '.leads_conversao lc ON lc.idlead = l.idlead
LEFT JOIN ', @source_db, '.corretores c ON c.idcorretor = l.idcorretor
LEFT JOIN ', @source_db, '.imobiliarias i ON i.idimobiliaria = l.idimobiliaria
LEFT JOIN ', @source_db, '.usuarios_adm u ON u.idusuario = l.idusuario
WHERE
    l.ativo = ''S''
GROUP BY
    l.idlead
ORDER BY
    referencia_data ASC
ON DUPLICATE KEY UPDATE
    referencia_data = VALUES(referencia_data),
    ativo = VALUES(ativo),
    idlead = VALUES(idlead),
    data_ultima_alteracao = VALUES(data_ultima_alteracao),
    tags = VALUES(tags),
    origens = VALUES(origens),
    conversoes = VALUES(conversoes),
    responsavel = VALUES(responsavel);');

PREPARE stmt FROM @query;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

## Tabela: leads_interacoes

### Limpar Dados Existentes

Antes de inserir novos dados, vamos truncar a tabela `leads_interacoes` no banco de dados `@target_db` para garantir que não haja dados antigos conflitando.

```sql
SET @truncate = CONCAT('TRUNCATE TABLE ', @target_db, '.leads_interacoes');
PREPARE stmt FROM @truncate;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

### Inserir Novos Dados

Agora, vamos inserir os dados na tabela `leads_interacoes` a partir do banco de dados `@source_db`.

```sql
SET @query = CONCAT('
INSERT INTO ', @target_db, '.leads_interacoes (
    referencia,
    referencia_data,
    ativo,
    idinteracao,
    idlead,
    data_cad,
    idcorretor,
    corretor,
    idimobiliaria,
    imobiliaria,
    tipo,
    situacao,
    descricao,
    enviar_corretor,
    enviar_imobiliaria,
    enviar_cliente,
    gestor_interacao
)
SELECT
    li.idinteracao as referencia,
    li.data_cad as referencia_data,
    li.ativo,
    li.idinteracao,
    li.idlead,
    li.data_cad,
    l.idcorretor,
    c.nome as corretor,
    l.idimobiliaria,
    i.nome as imobiliaria,
    li.tipo,
    IF(li.tipo = ''L'', li.situacao, NULL) AS situacao,
    li.descricao,
    IF(li.tipo = ''E'', li.enviar_corretor, NULL) AS enviar_corretor,
    IF(li.tipo = ''E'', li.enviar_imobiliaria, NULL) AS enviar_imobiliaria,
    IF(li.tipo = ''E'', li.enviar_cliente, NULL) AS enviar_cliente,
    adm.nome as gestor_interacao
FROM
    ', @source_db, '.leads_interacoes li
LEFT JOIN ', @source_db, '.leads l ON li.idlead = l.idlead
LEFT JOIN ', @source_db, '.usuarios_adm adm ON li.idusuario = adm.idusuario
LEFT JOIN ', @source_db, '.corretores c ON c.idcorretor = l.idcorretor
LEFT JOIN ', @source_db, '.imobiliarias i ON i.idimobiliaria = l.idimobiliaria
WHERE
    (li.ativo = ''S'') AND (l.ativo = ''S'')
GROUP BY
    li.data_cad
ORDER BY
    referencia_data ASC
ON DUPLICATE KEY UPDATE
    referencia_data = VALUES(referencia_data),
    ativo = VALUES(ativo),
    idinteracao = VALUES(idinteracao),
    idlead = VALUES(idlead),
    data_cad = VALUES(data_cad),
    idcorretor = VALUES(idcorretor),
    corretor = VALUES(corretor),
    idimobiliaria = VALUES(idimobiliaria),
    imobiliaria = VALUES(imobiliaria),
    tipo = VALUES(tipo),
    situacao = VALUES(situacao),
    descricao = VALUES(descricao),
    enviar_corretor = VALUES(enviar_corretor),
    enviar_imobiliaria = VALUES(enviar_imobiliaria),
    enviar_cliente = VALUES(enviar_cliente),
    gestor_interacao = VALUES(gestor_interacao);');

PREPARE stmt FROM @query;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

## Tabela: leads_perdas

### Limpar Dados Existentes

Antes de inserir novos dados, vamos truncar a tabela `leads_perdas` no banco de dados `@target_db` para garantir que não haja dados antigos conflitando.

```sql
SET @truncate = CONCAT('TRUNCATE TABLE ', @target_db, '.leads_perdas');
PREPARE stmt FROM @truncate;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

### Inserir Novos Dados

Agora, vamos inserir os dados na tabela `leads_perdas` a partir do banco de dados `@source_db`.

```sql
SET @query = CONCAT('
INSERT INTO ', @target_db, '.leads_perdas (
    referencia,
    referencia_data,
    ativo,
    idlead_reativacao,
    idlead,
    nome,
    data_perda,
    email,
    telefone,
    idusuario,
    painel_usuario
)
SELECT
    lr.idlead_reativacao as referencia,
    lr.data_cad as referencia_data,
    ''S'' as ativo,
    lr.idlead_reativacao,
    l.idlead,
    l.nome,
    lr.data_cad as data_perda,
    l.email,
    l.telefone,
    lr.idusuario,
    lr.painel as painel_usuario
FROM
    ', @source_db, '.leads_reativacao lr FORCE INDEX (idx_leads_reativacao_data_cad)
INNER JOIN ', @source_db, '.leads l ON lr.idlead = l.idlead
WHERE
    (lr.tipo = ''cancelada'')
    AND (l.ativo = ''S'')
GROUP BY
    lr.data_cad
ORDER BY
    referencia_data ASC
ON DUPLICATE KEY UPDATE
    referencia_data = VALUES(referencia_data),
    ativo = VALUES(ativo),
    idlead_reativacao = VALUES(idlead_reativacao),
    idlead = VALUES(idlead),
    nome = VALUES(nome),
    data_perda = VALUES(data_perda),
    email = VALUES(email),
    telefone = VALUES(telefone),
    idusuario = VALUES(idusuario),
    painel_usuario = VALUES(painel_usuario);');

PREPARE stmt FROM @query;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

## Tabela: leads_tarefas

### Limpar Dados Existentes

Antes de inserir novos dados, vamos truncar a tabela `leads_tarefas` no banco de dados `@target_db` para garantir que não haja dados antigos conflitando.

```sql
SET @truncate = CONCAT('TRUNCATE TABLE ', @target_db, '.leads_tarefas');
PREPARE stmt FROM @truncate;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

### Inserir Novos Dados

Agora, vamos inserir os dados na tabela `leads_tarefas` a partir do banco de dados `@source_db`.

```sql
SET @query = CONCAT('
INSERT INTO ', @target_db, '.leads_tarefas (
    referencia,
    referencia_data,
    ativo,
    idtarefa,
    data_cad,
    data,
    situacao,
    idresponsavel,
    tipo_responsavel,
    responsavel,
    funcionalidade,
    idlead,
    idinteracao,
    tipo_interacao,
    idempreendimento,
    nome_empreendimento
)
SELECT
    t.idtarefa as referencia,
    t.data_cad as referencia_data,
    t.ativo,
    t.idtarefa,
    t.data_cad,
    t.data,
    t.situacao,
    t.idresponsavel,
    t.tipo_responsavel,
    COALESCE(ua.nome, c.nome, ui.nome, up.nome) AS responsavel,
    t.funcionalidade,
    t.idfuncionalidade as idlead,
    t.idinteracao,
    t.tipo_interacao,
    empta.idempreendimento,
    empta.nome as nome_empreendimento
FROM
    ', @source_db, '.tarefas t
INNER JOIN ', @source_db, '.leads l ON t.idfuncionalidade = l.idlead
LEFT JOIN ', @source_db, '.usuarios_adm ua ON ua.idusuario = t.idresponsavel AND t.tipo_responsavel = ''G''
LEFT JOIN ', @source_db, '.corretores c ON c.idcorretor = t.idresponsavel AND t.tipo_responsavel = ''C''
LEFT JOIN ', @source_db, '.usuarios_imobiliarias ui ON ui.idusuario = t.idresponsavel AND t.tipo_responsavel = ''I''
LEFT JOIN ', @source_db, '.usuarios_pdv up ON up.idusuario = t.idresponsavel AND t.tipo_responsavel = ''P''
LEFT JOIN ', @source_db, '.empreendimentos empta ON empta.idempreendimento = t.idempreendimento_visita
WHERE
    t.ativo = ''S''
GROUP BY
    t.data_cad
ORDER BY
    referencia_data ASC
ON DUPLICATE KEY UPDATE
    referencia_data = VALUES(referencia_data),
    ativo = VALUES(ativo),
    idtarefa = VALUES(idtarefa),
    data_cad = VALUES(data_cad),
    data = VALUES(data),
    situacao = VALUES(situacao),
    idresponsavel = VALUES(idresponsavel),
    tipo_responsavel = VALUES(tipo_responsavel),
    responsavel = VALUES(responsavel),
    funcionalidade = VALUES(funcionalidade),
    idlead = VALUES(idlead),
    idinteracao = VALUES(idinteracao),
    tipo_interacao = VALUES(tipo_interacao),
    idempreendimento = VALUES(idempreendimento),
    nome_empreendimento = VALUES(nome_empreendimento);');

PREPARE stmt FROM @query;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```


## Tabela: leads_workflow_tempo

### Limpar Dados Existentes

Antes de inserir novos dados, vamos truncar a tabela `leads_workflow_tempo` no banco de dados `@target_db` para garantir que não haja dados antigos conflitando.

```sql
SET @truncate = CONCAT('TRUNCATE TABLE ', @target_db, '.leads_workflow_tempo');
PREPARE stmt FROM @truncate;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

### Inserir Novos Dados

Agora, vamos inserir os dados na tabela `leads_workflow_tempo` a partir do banco de dados `@source_db`.

```sql
SET @query = CONCAT('
INSERT INTO ', @target_db, '.leads_workflow_tempo (
    referencia,
    referencia_data,
    ativo,
    idmomento_lead,
    idlead,
    idusuario,
    nome_usuario,
    painel_usuario,
    momentos_lead,
    data_cad,
    data_sincronizacao
)
SELECT
    lwt.idtempo as referencia,
    lwt.data_cad as referencia_data,
    ''S'' as ativo,
    lwt.idtempo,
    lwt.idlead,
    lwt.idsituacao as idusuario, -- Assumindo que lwt.idsituacao está sendo usado como idusuario
    lw.nome as nome_usuario,
    lw.sigla as painel_usuario,
    lw.nome as momentos_lead,
    lwt.data_cad,
    NULL as data_sincronizacao -- Data de sincronização não fornecida no SELECT original
FROM
    ', @source_db, '.leads_workflow_tempo lwt FORCE INDEX (idx_leads_workflow_tempo_data_cad)
INNER JOIN ', @source_db, '.leads_workflow lw ON lwt.idsituacao = lw.idsituacao
INNER JOIN ', @source_db, '.leads l ON lwt.idlead = l.idlead
WHERE
    (lwt.idlead IS NOT NULL)
    AND (l.ativo = ''S'')
ORDER BY
    referencia_data ASC
ON DUPLICATE KEY UPDATE
    referencia_data = VALUES(referencia_data),
    ativo = VALUES(ativo),
    idmomento_lead = VALUES(idmomento_lead),
    idlead = VALUES(idlead),
    idusuario = VALUES(idusuario),
    nome_usuario = VALUES(nome_usuario),
    painel_usuario = VALUES(painel_usuario),
    momentos_lead = VALUES(momentos_lead),
    data_cad = VALUES(data_cad),
    data_sincronizacao = VALUES(data_sincronizacao);');

PREPARE stmt FROM @query;
EXECUTE stmt;
DEALLOCATE PREPARE stmt;
```

## Considerações Finais

Certifique-se de que todos os comandos SQL foram executados com sucesso e verifique os dados nas tabelas do banco de dados `@target_db` para garantir que a migração foi realizada corretamente.
