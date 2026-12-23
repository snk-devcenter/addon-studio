---
name: business-rule
description: Cria, revisa e refatora regras de negócio Sankhya com `@BusinessRule` (interface `Regra` + `ContextoRegra`) para barramento de eventos do módulo comercial, liberação de limite e regras transacionais. Use ao criar, alterar, revisar, auditar ou padronizar regras de negócio do comercial (nota, pedido, fatura, limite de crédito), ao implementar `beforeInsert`/`beforeUpdate`/`beforeDelete`/`afterInsert`/`afterUpdate`/`afterDelete` de `Regra`, ao trabalhar com arquivos `*Regra.java`, ou ao tocar em código com `@BusinessRule`. NÃO usar quando o documento é Nota de Entrada (compra) ou quando o gancho é o ponto de confirmação em si, na Central ou no Portal de Vendas — isso é `@Callback`/`ICustomCallBack`, skill `callback`. NÃO usar para evento de persistência de qualquer tabela — documento nativo (pedido, nota) ou tabela `AD_` do próprio addon — fora do barramento: validar/preencher campo no insert, auditoria de alteração (quem mudou e quando), mudança de status, bloquear exclusão — isso é `@Listener`/`PersistenceEventAdapter`, skill `listener`.
license: MIT
compatibility: Sankhya Addon Studio 2.0 (Wildfly/EJB + JAPE SDK). Java 8, Gradle, ISO-8859-1.
---

# Regra de Negocio (`@BusinessRule`) — Addon Studio 2.0

`@BusinessRule` implementa logica automatica disparada por eventos do ciclo de vida comercial — principalmente **confirmacao e faturamento** de documentos (Pedidos, Notas de Venda). Disponivel a partir do Addon Studio 2.0.

> **Referencias complementares:**
> - `dependency-injection` — Injecao de dependencia (Guice)

---

## 1. Quando usar — `@BusinessRule` vs `@Callback` vs `@Listener`

| Hook              | Escopo                                                        | Quando usar                                                                                      |
|:------------------|:--------------------------------------------------------------|:-------------------------------------------------------------------------------------------------|
| `@BusinessRule`   | Notas de Saida e Mov. Interna (Vendas, Remessas, etc.)        | Logica que interage com barramento de regras (`ContextoRegra`): liberacoes de limite, validacoes complexas na confirmacao/faturamento. |
| `@Callback`       | Todos documentos comerciais, incluindo Notas de Entrada       | Eventos de negocio onde `@BusinessRule` nao atua (ex: notas de compra) ou quando barramento nao e necessario. Skill `callback`. |
| `@Listener`       | Operacoes CRUD (insert/update/delete) em qualquer entidade    | Validacoes e modificacoes de campo disparadas ao salvar/excluir. Preferir para CRUD simples.     |

**Regra rapida:**
- Liberacao de limite em nota de venda? `@BusinessRule`.
- Validar nota de compra na confirmacao? `@Callback` — skill `callback`.
- Logica ao salvar/excluir qualquer registro? `@Listener`.

---

## 2. Anatomia de um `@BusinessRule`

```java
import br.com.sankhya.jape.vo.DynamicVO;
import br.com.sankhya.modelcore.comercial.Regra;
import br.com.sankhya.modelcore.comercial.ContextoRegra;
import br.com.sankhya.studio.annotations.hooks.BusinessRule;
import com.google.inject.Inject;

@BusinessRule(description = "Valida desconto na confirmacao")
public class ValidacaoDescontoRegra implements Regra {

    private final DescontoService descontoService;

    @Inject
    public ValidacaoDescontoRegra(DescontoService descontoService) {
        this.descontoService = descontoService;
    }

    @Override
    public void beforeUpdate(ContextoRegra ctx) throws Exception {
        DynamicVO notaVO = (DynamicVO) ctx.getPrePersistEntityState().getNewVO();
        // logica de negocio delegada ao Service
        descontoService.validar(notaVO, ctx.getBarramentoRegra());
    }

    // A interface exige os 6 metodos (sem default) — deixe vazios os que nao usar
    @Override public void beforeInsert(ContextoRegra ctx) throws Exception {}
    @Override public void afterInsert(ContextoRegra ctx) throws Exception {}
    @Override public void afterUpdate(ContextoRegra ctx) throws Exception {}
    @Override public void beforeDelete(ContextoRegra ctx) throws Exception {}
    @Override public void afterDelete(ContextoRegra ctx) throws Exception {}
}
```

---

## 3. Atributo da anotacao `@BusinessRule`

| Atributo      | Obrigatorio | Descricao                                                       |
|:--------------|:------------|:----------------------------------------------------------------|
| `description` | Sim         | Descricao legivel da regra — aparece nos logs e configuracoes.  |

---

## 4. Interface `Regra` — Metodos disponíveis

A interface declara **6 metodos abstratos, sem default** — toda classe `implements Regra` precisa declarar os 6. Implemente a logica nos necessarios e deixe corpo vazio nos demais.

| Metodo             | Quando dispara                                      | Foco da `@BusinessRule`                   |
|:-------------------|:----------------------------------------------------|:------------------------------------------|
| `beforeInsert(ctx)`| Antes de inserir o documento                        | Raramente usado — prefira `@Listener`     |
| `afterInsert(ctx)` | Apos inserir o documento                            | Raramente usado — prefira `@Listener`     |
| `beforeUpdate(ctx)`| Antes de atualizar (inclui confirmacao/faturamento) | **Caso de uso principal**                 |
| `afterUpdate(ctx)` | Apos atualizar, ainda na transacao (inclui confirmacao/faturamento) | Agendar integracao com `AfterCommit` |
| `beforeDelete(ctx)`| Antes de excluir o documento                        | Raramente usado — prefira `@Listener`     |
| `afterDelete(ctx)` | Apos excluir o documento                            | Raramente usado — prefira `@Listener`     |

---

## 5. `ContextoRegra` — API

> Imports usados nos trechos: `br.com.sankhya.jape.vo.DynamicVO` e, para propriedades de sessao, `br.com.sankhya.jape.core.JapeSession`.

### Acessar dados da nota

```java
// Estado atual (com modificacoes do evento)
DynamicVO notaVO = (DynamicVO) ctx.getPrePersistEntityState().getNewVO();

// Estado anterior (disponivel em beforeUpdate e beforeDelete)
DynamicVO oldNotaVO = (DynamicVO) ctx.getPrePersistEntityState().getOldVO();

// Leitura de campos do DynamicVO
BigDecimal nuNota      = notaVO.asBigDecimal("NUNOTA");
String     confirmada  = notaVO.asString("CONFIRMADA");
BigDecimal percDesc    = notaVO.asBigDecimal("PERCDESC");

// Escrita de campo (modificacao em memoria, persiste com a transacao)
notaVO.setProperty("OBSERVACAO", "Conferido automaticamente.");
```

### Interagir com barramento de regras

```java
// Aviso nao bloqueante para o usuario
ctx.getBarramentoRegra().addMensagem("Desconto acima do limite — aviso gerado.");

// Solicitacao de liberacao de limite (evento deve estar cadastrado no sistema)
LiberacaoSolicitada lib = new LiberacaoSolicitada(
    notaVO.asBigDecimal("NUNOTA"),  // numero da nota
    "TGFCAB",                       // tabela
    2000,                           // ID do evento de liberacao
    BigDecimal.ONE                  // ID do usuario solicitante
);
lib.setPendente(true);
ctx.getBarramentoRegra().addLiberacaoSolicitada(lib);
```

### Bloquear a operacao

```java
// Lance excecao — mensagem exibida ao usuario e transacao revertida
throw new LimiteCreditoExcedidoException("Limite de credito excedido. Operacao bloqueada."); // excecao tipada do projeto
```

---

## 6. Detectar o momento da confirmacao

O evento `beforeUpdate` dispara em varios momentos. Para agir somente na confirmacao:

```java
@Override
public void beforeUpdate(ContextoRegra ctx) throws Exception {
    DynamicVO notaVO    = (DynamicVO) ctx.getPrePersistEntityState().getNewVO();
    DynamicVO oldNotaVO = (DynamicVO) ctx.getPrePersistEntityState().getOldVO();

    // Comparar CONFIRMADA entre old e new — alternativa: JapeSession.getProperty("CabecalhoNota.confirmando.nota") (Exemplo 1)
    boolean isConfirmando = "S".equals(notaVO.asString("CONFIRMADA"))
        && (oldNotaVO == null || !"S".equals(oldNotaVO.asString("CONFIRMADA")));

    if (!isConfirmando) return;

    // ... logica especifica da confirmacao
}
```

---

## 7. Exemplos completos

### Exemplo 1: Solicitacao de liberacao de limite

```java
import br.com.sankhya.jape.core.JapeSession;
import br.com.sankhya.jape.vo.DynamicVO;
import br.com.sankhya.modelcore.comercial.Regra;
import br.com.sankhya.modelcore.comercial.ContextoRegra;
import br.com.sankhya.modelcore.comercial.LiberacaoSolicitada;
import br.com.sankhya.studio.annotations.hooks.BusinessRule;
import com.google.inject.Inject;
import java.math.BigDecimal;

@BusinessRule(description = "Solicita liberacao para vendas com desconto alto")
public class LiberacaoDescontoRegra implements Regra {

    @Override
    public void beforeUpdate(ContextoRegra ctx) throws Exception {
        DynamicVO notaVO = (DynamicVO) ctx.getPrePersistEntityState().getNewVO();

        Boolean isConfirmando = (Boolean) JapeSession.getProperty("CabecalhoNota.confirmando.nota");
        if (!Boolean.TRUE.equals(isConfirmando)) return;

        BigDecimal percDesc = notaVO.asBigDecimal("PERCDESC");
        if (percDesc == null || percDesc.compareTo(new BigDecimal("10")) <= 0) return;

        LiberacaoSolicitada lib = new LiberacaoSolicitada(
            notaVO.asBigDecimal("NUNOTA"),
            "TGFCAB",
            2000,           // ID do evento de liberacao cadastrado no sistema
            BigDecimal.ONE
        );
        lib.setPendente(true);

        ctx.getBarramentoRegra().addLiberacaoSolicitada(lib);
        ctx.getBarramentoRegra().addMensagem("Solicitacao de liberacao enviada para desconto acima de 10%.");
    }

    // interface exige os 6; deixe vazios os que nao usar
    @Override public void beforeInsert(ContextoRegra ctx) throws Exception {}
    @Override public void afterInsert(ContextoRegra ctx) throws Exception {}
    @Override public void afterUpdate(ContextoRegra ctx) throws Exception {}
    @Override public void beforeDelete(ContextoRegra ctx) throws Exception {}
    @Override public void afterDelete(ContextoRegra ctx) throws Exception {}
}
```

### Exemplo 2: Modificar campo somente na confirmacao

```java
@BusinessRule(description = "Adiciona observacao de conferencia na confirmacao")
public class AdicionaObservacaoConfirmacaoRegra implements Regra {

    @Override
    public void beforeUpdate(ContextoRegra ctx) throws Exception {
        DynamicVO notaVO    = (DynamicVO) ctx.getPrePersistEntityState().getNewVO();
        DynamicVO oldNotaVO = (DynamicVO) ctx.getPrePersistEntityState().getOldVO();

        boolean isConfirmando = "S".equals(notaVO.asString("CONFIRMADA"))
            && (oldNotaVO == null || !"S".equals(oldNotaVO.asString("CONFIRMADA")));

        if (!isConfirmando) return;

        String obsAtual = notaVO.asString("OBSERVACAO");
        String novaObs  = "Nota conferida e confirmada pelo sistema.";
        notaVO.setProperty("OBSERVACAO", obsAtual == null ? novaObs : obsAtual + "\n" + novaObs);
    }

    // interface exige os 6; deixe vazios os que nao usar
    @Override public void beforeInsert(ContextoRegra ctx) throws Exception {}
    @Override public void afterInsert(ContextoRegra ctx) throws Exception {}
    @Override public void afterUpdate(ContextoRegra ctx) throws Exception {}
    @Override public void beforeDelete(ContextoRegra ctx) throws Exception {}
    @Override public void afterDelete(ContextoRegra ctx) throws Exception {}
}
```

### Exemplo 3: Integracao depois do commit da confirmacao

```java
@BusinessRule(description = "Envia nota para sistema externo apos confirmacao")
public class IntegracaoExternaRegra implements Regra {

    private final IntegracaoService integracaoService;
    private final AfterCommit afterCommit;

    @Inject
    public IntegracaoExternaRegra(IntegracaoService integracaoService, AfterCommit afterCommit) {
        this.integracaoService = integracaoService;
        this.afterCommit = afterCommit;
    }

    @Override
    public void afterUpdate(ContextoRegra ctx) throws Exception {
        DynamicVO notaVO    = (DynamicVO) ctx.getPrePersistEntityState().getNewVO();
        DynamicVO oldNotaVO = (DynamicVO) ctx.getPrePersistEntityState().getOldVO();

        boolean isConfirmando = "S".equals(notaVO.asString("CONFIRMADA"))
            && (oldNotaVO == null || !"S".equals(oldNotaVO.asString("CONFIRMADA")));

        if (!isConfirmando) return;

        BigDecimal nuNota = notaVO.asBigDecimal("NUNOTA");

        // So sai se a confirmacao commitar; em rollback, nada e enviado
        afterCommit.run(() -> integracaoService.enviar(nuNota));
    }

    // interface exige os 6; deixe vazios os que nao usar
    @Override public void beforeInsert(ContextoRegra ctx) throws Exception {}
    @Override public void beforeUpdate(ContextoRegra ctx) throws Exception {}
    @Override public void afterInsert(ContextoRegra ctx) throws Exception {}
    @Override public void beforeDelete(ContextoRegra ctx) throws Exception {}
    @Override public void afterDelete(ContextoRegra ctx) throws Exception {}
}
```

---

## 8. Boas Praticas

- **Velocidade**: Regra roda dentro da transacao da confirmacao. Deve executar em milissegundos.
- **`@Transactional` no service chamado daqui: confira o `TxType`.** A regra ja roda dentro da sessao e da transacao da operacao. `@Transactional` bare (`REQUIRED`, o default) entra nessa transacao — caso seguro. `REQUIRES_NEW` suspende a transacao da operacao e commita por conta propria: se a operacao for revertida depois, o que ele gravou fica. `NOT_SUPPORTED` roda fora dela e nao participa do commit/rollback. Nada falha na hora — o bug so aparece quando a operacao da erro depois da chamada.
- **Integracao externa nunca dentro da transacao**: chamada HTTP/Web Service direto na regra segura a transacao da confirmacao. Agende para depois do commit com `AfterCommit` (`addOnSucessTXTask`, skill `listener`, secao 9) — a tarefa roda sem transacao e excecao nela e engolida, entao trate e logue dentro. Entrega que nao pode se perder: tabela-fila + `@Job`.
- **`CompletableFuture`/`ExecutorService` direto na regra dispara antes do commit**: se a confirmacao der rollback depois, a chamada ja saiu.
- **Classe enxuta (boa pratica)**: a classe da `@BusinessRule` filtra o evento e delega a regra para outra classe injetada (ex.: service `@Component`) — a organizacao em camadas e do projeto.
- **Feedback ao usuario**: Use `addMensagem()` para informar acoes automaticas executadas.
- **Excecoes para bloqueio**: lance excecao tipada do projeto com mensagem clara para impedir a operacao.

---

## 9. Anti-Patterns (PROIBIDO)

| Anti-Pattern                                   | Correcao                                                    |
|:-----------------------------------------------|:------------------------------------------------------------|
| Usar para CRUD simples (salvar/excluir)         | Usar `@Listener`                                            |
| Chamada sincrona a API/Web Service              | `AfterCommit` (depois do commit) ou tabela-fila + `@Job`    |
| Usar `afterInsert` para validacao               | Validar antes de gravar — `@Listener` `beforeInsert` (ou `beforeUpdate` da regra na confirmacao) |
| `new` em dependencias gerenciadas               | Injetar via construtor com `@Inject`                        |
| Usar para Notas de Entrada (compras)            | Usar `@Callback` — skill `callback`                         |

---

## 10. Checklist: Novo `@BusinessRule`

1. [ ] Confirmar que o caso de uso e especifico de nota de saida/mov. interna — senao usar `@Callback` (skill `callback`) ou `@Listener`.
2. [ ] Criar classe implementando `Regra` (nomear `<Feature>Regra`).
3. [ ] Anotar com `@BusinessRule(description = "...")`.
4. [ ] Injetar dependencias via construtor com `@Inject` (Guice).
5. [ ] Implementar a logica so nos metodos de evento necessarios; os demais ficam com corpo vazio (a interface exige os 6).
6. [ ] Detectar o momento correto (confirmacao, faturamento) via comparacao `oldVO`/`newVO` ou `JapeSession`.
7. [ ] Delegar logica de negocio para Service (`@Component`).
8. [ ] Integracoes externas: fora da transacao — `AfterCommit` ou tabela-fila + `@Job`.
9. [ ] Fornecer feedback ao usuario via `addMensagem()` ou excecao com mensagem clara.
10. [ ] Registrar no modulo Guice os **services/dependencias injetados** na classe — a classe da regra em si nao precisa de binding (o SDK a descobre pela anotacao `@BusinessRule`). Ver `dependency-injection`.


## Skills relacionadas

- `callback` — o outro gancho de confirmacao: Notas de Entrada e a confirmacao em si (Central/Portal)
- `action-button` — botão dispara fluxo que pode invocar regra
- `controller` — controller pode invocar regra via barramento
- `entity` — entidade alvo do evento
- `repository` — acesso a dados dentro da regra
- `dependency-injection` — wiring Guice dos services injetados na regra
- `test` — JUnit + Mockito da `Regra`
