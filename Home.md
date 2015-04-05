Welcome to the getlex wiki!


# Lembretes

## para o Mantenedor
Apenas quem mantém o repositório principal (LexML.gov.br) ou quem mantém espelho, precisa atualizar a tabela de prefixos... A seguir um lembrete dos comandos em uso, que podem ser alterados a qualquer momento, desde que sem interferir nas convenções já adotadas pelo *Projeto `getlex`*. 

```sql
-- 
-- refresh escopo.
-- OBS: mantenedor before to export, user after copy,
--  COPY lexml.urn_prefixos FROM '/yourLocalPath/getlex/data/autoridades.csv' DELIMITER ',' CSV HEADER
-- 
UPDATE lexml.urn_prefixos SET escopo=NULL;
UPDATE lexml.urn_prefixos SET escopo='jus' WHERE prefixo ~ '(justica|acordao)';
UPDATE lexml.urn_prefixos SET escopo='bib' WHERE prefixo LIKE '%biblioteca%';
UPDATE lexml.urn_prefixos SET escopo='prj' WHERE prefixo LIKE '%projeto%';
UPDATE lexml.urn_prefixos SET escopo='pub' WHERE prefixo LIKE '%:publicacao.oficial%';
UPDATE lexml.urn_prefixos SET escopo='leg' WHERE escopo IS NULL;
```

```
psql -h localhost -p 5432 -U postgres -c \"
 COPY (SELECT id,prefixo,escopo,kx_n_urns FROM lexml.urn_prefixos) TO STDOUT WITH DELIMITER ',' CSV HEADER
\" > urn_prefixos.csv
```
