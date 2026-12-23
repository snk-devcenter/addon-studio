# Aba filha de pai com chave composta: conferência pós-deploy

O padrão e as regras estão na `SKILL.md`, seção 1.7, "Aba filha de pai com chave composta". Aqui fica como confirmar, depois do deploy, que a ligação subiu com todos os campos.

## 1. `server.log`

Este aviso, com o nome da ligação pai → filha, aparece quando a ligação ficou parcial:

```
Foi identificada uma ligação entre 'PrxXyzContrato->PrxXyzParcela' que não pertence ao domínio '<addon>'.
Por isso, ligações similares serão ignoradas, o que pode gerar inconsistências.
```

Se ele aparece, o `<fields>` do XML e a ligação gravada divergem. A correção está na regra 4 da seção 1.7 da `SKILL.md`.

## 2. Campos gravados na ligação

Os campos listados têm que ser **todos** os do `<fields>` da `<relation>` no XML. Faltou campo: ligação parcial.

**Oracle**

```sql
SELECT IO.NOMEINSTANCIA ORIGEM, ID.NOMEINSTANCIA DESTINO,
       LISTAGG(CO.NOMECAMPO, ',') WITHIN GROUP (ORDER BY CO.NOMECAMPO) CAMPOS
  FROM TDDLIG L
  JOIN TDDINS IO ON IO.NUINSTANCIA = L.NUINSTORIG
  JOIN TDDINS ID ON ID.NUINSTANCIA = L.NUINSTDEST
  JOIN TDDLGC C  ON C.NUINSTORIG = L.NUINSTORIG AND C.NUINSTDEST = L.NUINSTDEST
  JOIN TDDCAM CO ON CO.NUCAMPO = C.NUCAMPOORIG
 WHERE ID.NOMETAB = '<TABELA_FILHA>'
 GROUP BY IO.NOMEINSTANCIA, ID.NOMEINSTANCIA;
```

**MSSQL**

```sql
SELECT IO.NOMEINSTANCIA ORIGEM, ID.NOMEINSTANCIA DESTINO,
       STRING_AGG(CO.NOMECAMPO, ',') WITHIN GROUP (ORDER BY CO.NOMECAMPO) CAMPOS
  FROM TDDLIG L
  JOIN TDDINS IO ON IO.NUINSTANCIA = L.NUINSTORIG
  JOIN TDDINS ID ON ID.NUINSTANCIA = L.NUINSTDEST
  JOIN TDDLGC C  ON C.NUINSTORIG = L.NUINSTORIG AND C.NUINSTDEST = L.NUINSTDEST
  JOIN TDDCAM CO ON CO.NUCAMPO = C.NUCAMPOORIG
 WHERE ID.NOMETAB = '<TABELA_FILHA>'
 GROUP BY IO.NOMEINSTANCIA, ID.NOMEINSTANCIA;
```

A consulta só lê o dicionário. Nada de `INSERT`/`UPDATE` nessas tabelas para corrigir o resultado: ver regra 4 da seção 1.7.

## 3. Tela aberta com metadado antigo

Depois de trocar a chave de uma tabela que já estava aberta na tela, o navegador guarda os metadados antigos e continua pedindo o campo que saiu: `Propriedade 'X' não existe para o ValueObject`. Feche a tela e recarregue com Ctrl+Shift+R. Se persistir, reinicie o servidor.
