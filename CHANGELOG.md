# Changelog

Todas as mudanças relevantes deste repositório são registradas aqui.

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/); versionamento segue [SemVer](https://semver.org/lang/pt-BR/).

Toda PR adiciona sua entrada em **[Não publicado]**. A versão só é atribuída no corte da release — ver `CLAUDE.md`.

Tipos de entrada: `Adicionado`, `Alterado`, `Corrigido`, `Removido`, `Depreciado`, `Segurança`.

## [Não publicado]

## [3.5.9] - 2026-12-22

### Adicionado

- Skill `data-dictionary` documenta a aba filha de pai com chave composta: ligação por todos os campos da chave já no primeiro deploy, como corrigir ligação que subiu parcial e como conferir no `server.log` e no dicionário.

### Corrigido

- Skill `data-dictionary` deixa de mostrar `@form-filter` em aba `OneToMany`: o exemplo passa a ser de pesquisa, que é o que o `@form-filter` filtra.
- Scripts Python de conversão da skill `encoding` e do sub-agent `troubleshooter` deixam de esvaziar o arquivo quando há caractere fora do ISO-8859-1 (travessão, aspas curvas): o arquivo fica intacto e o script avisa.

## [3.5.8] - 2026-12-22

### Alterado

- Skill `build` usa `./gradlew` como padrão e `gradle` só em projeto sem wrapper; skills `sankhya-js` e `retrofit` seguem a mesma forma.
- Sub-agent `addon-reviewer` trata `serviceName` sem sufixo `SP` como blocker.
- Skill `controller` apresenta o controller fino como boa prática também no checklist.

### Corrigido

- Skill `callback` agenda integração externa com `AfterCommit` ou tabela-fila + `@Job`: `CompletableFuture` disparava antes do commit e a chamada saía mesmo com rollback.
- Skill `database` e sub-agent `dbscript-builder` deixam de autorizar coluna nova em tabela nativa, em contradição com a regra de tabela de extensão.
- Sub-agent `dbscript-builder` gera coluna decimal como `FLOAT(53)`/`FLOAT(126)`, igual à skill `database`.
- Skill `business-rule` esclarece que `afterUpdate` ainda roda dentro da transação.
- Frontmatter das skills declara a licença `MIT`, a mesma do repositório.

## [3.5.7] - 2026-12-21

### Adicionado

- Skill `data-dictionary` mapeia a cascata do `<relation>` (`insert`, `update`, `removeCascade`) por cenário e documenta a propriedade de campo `cleanOnCopy`, que limpa o campo quando o usuário duplica o registro na tela.

## [3.5.6] - 2026-11-27

### Adicionado

- Skill `sankhya-js` documenta o `MGEParameters` e o `launcher/<Tela>.parameters` para ler parâmetro do sistema na tela sem criar `@Controller`, e a skill `value` aponta para esse caminho.

### Corrigido

- Skill `merge-on-root` exige FK física da tabela de extensão para a raiz (`ON DELETE CASCADE`): sem ela a PK da raiz vira campo de pesquisa e cadastrar registro novo falha com `CORE_E01315`; skill `database` e sub-agent `dbscript-builder` registram a exceção à regra de não declarar FK.

## [3.5.5] - 2026-11-24

### Adicionado

- Skill `repository` documenta o `EntityDynamicVO`, que converte a entidade lida pelo repository em `DynamicVO` para código legado da plataforma, e a skill `test` mostra como testá-lo.

## [3.5.4] - 2026-11-12

### Alterado

- Skills `test`, `sankhya-utils` e `repository` disparam com mais firmeza em pedido sem termo do SDK: proteger regra contra regressão sem dizer "teste", arredondar/formatar valor "pra mostrar" e listagem paginada sem rota.

## [3.5.3] - 2026-11-10

### Corrigido

- Skill `listener` valida o tipo do evento em cada fábrica do `EventEntity` e adiciona `afterPersist` para os eventos `after*`, com a tabela evento → fábrica; skill `test` stuba `getType()` do evento no teste de listener.

## [3.5.2] - 2026-11-06

### Adicionado

- Skill `listener` ensina a rodar efeito externo (HTTP, e-mail, fila) só depois do commit com `addOnSucessTXTask`, e as skills `job` e `business-rule` apontam para o padrão.
- Skill `repository` documenta `saveNew()` e a diferença para o upsert do `save()`.
- Skill `data-dictionary` avisa que `<ui>` e `<dynamicForm>` intercalados no mesmo `<folder>` descartam telas em silêncio e que `license` no menu quebra o `clean test`.
- Skills `database` e `data-dictionary` avisam que `--` dentro de comentário XML derruba o `convertMetadata`.
- Skill `database` documenta que `<sql>` com erro vira `FORCED_IGNORE` sem abortar o arquivo, que `ADD ... DEFAULT` em tabela nativa pode cair em trigger e que Oracle 11g é o mínimo suportado.
- Skill `jsp` documenta as armadilhas de parâmetro nomeado da `<snk:query>`, o bind de DATE que perde o índice e como obter o usuário logado sem `AuthenticationInfo.getCurrent()`.
- Skill `listener` avisa que `""` gravado pelo nativo em coluna numérica quebra o `fromVO`.
- Skill `dependency-injection` aponta o `.env` com `STUDIO_FEATURE_SDK=true` quando a DI não é gerada.

### Corrigido

- Skill `entity` decide o tipo do `value` do enum pelo `dataType` do dicionário, não pela coluna física: `LISTA` sobre coluna NUMBER pede `String`.
- Skills `entity` e `data-dictionary` deixam de exigir XML no `datadictionary/` para tabela nativa só lida pelo addon.
- Skill `data-dictionary` orienta `TEXTO` + `String` para VARCHAR e `CAIXA_TEXTO` + `char[]` só para CLOB.
- Skill `repository` deixa de ensinar campo S/N de tabela nativa como parâmetro `Boolean` de `@Criteria`, que dá `ORA-01722`.
- Skill `macros` deixa de recomendar `maxLines()`, que gera SQL inválido, e passa a exigir colchete em `diffdays`/`diffhour`.
- Skill `business-rule` troca o `CompletableFuture.runAsync` do exemplo de integração, que disparava antes do commit, pelo agendamento depois do commit.
- Skills `controller` e `job` explicam que o `@Transactional` de método não vai para o descritor EJB.

## [3.5.1] - 2026-11-06

### Corrigido

- Skills `data-dictionary` e `entity` mapeiam `CAIXA_TEXTO`/`HTML` como `char[]` e `ARQUIVO`/`MULTIPLOS_ARQUIVOS`/`IMAGEM` como `byte[]`, em vez de `String`, que quebrava `save` e `fromVO` no servidor; o sub-agent `addon-reviewer` aponta o `String` como blocker e a skill `test` ensina o teste de `EntityMapper.fromVO` que pega o erro sem servidor.
- Skill `data-dictionary` cita `DataType.TEXT_BOX` para `CAIXA_TEXTO` no lugar de `DataType.LARGE_TEXT`, constante que não existe no SDK.

### Alterado

- README documenta que, em contas Team e Enterprise, os hooks de contexto do plugin dependem de instalação gerenciada pela organização e que o `/addon-studio:init` cobre as regras nesse caso.

## [3.5.0] - 2026-10-28

### Adicionado

- Skill `init` declara o `addon-studio` no `.claude/settings.json` do projeto, para que quem clonar receba o marketplace e o aviso de plugin não instalado; o `ADDON.md` instrui o agente a pedir a instalação quando as skills do plugin não estiverem na sessão.
- Plugin avisa na linha de dica do prompt e num toast quando há versão nova publicada, com o comando de atualização, e quando o `docs/ADDON.md` do projeto ficou desatualizado em relação ao plugin instalado.
- Skill `init` liga o `autoUpdate` do marketplace `snk-devcenter` no `.claude/settings.json` do projeto: o Claude Code passa a atualizar o plugin sozinho.

## [3.4.6] - 2026-10-16

### Adicionado

- Skill `type-adapter` ensina a trocar o tipo de uma coluna, inclusive de entidade nativa, por um value object de domínio com `TypeAdapter`, e alerta que o adapter é global por tipo e não vale para parâmetro de `@Criteria`, que deve receber o valor primitivo. Skills `entity` e `repository` remetem a ela.

### Alterado

- Skill `type-adapter` deixa de sobrescrever `setType` com corpo vazio nos exemplos e no checklist: o método é `default` em `TypeAdapter` e só precisa ser implementado quando o adaptador depende do subtipo concreto.

### Corrigido

- Skill `entity` manda o enum de coluna NUMBER/INT com lista de opções usar `private final BigDecimal value` (texto/char continua `String`): com `String`, o `EnumAdapter` gravava texto no VO e `vo.asInt`/`asBigDecimal` lançava `ClassCastException`, inclusive em listener nativo.

## [3.4.5] - 2026-10-09

### Alterado

- Padrão de entidade tipada da skill `listener` passa a se chamar `EventEntity`, com API em inglês: `fromInsert`, `fromUpdate`, `entity()` e `writeChanges()` (antes `EntidadeDoEvento`, `daInclusao`, `daAlteracao`, `entidade()` e `gravarAlteracoes()`).

### Corrigido

- Exemplo de anatomia da skill `listener` deixa de reaproveitar o `beforeInsert` no `beforeUpdate`: no update o VO só traz o delta, e o campo não alterado entrava como zero no cálculo. O exemplo lê o valor novo do campo alterado e o anterior via `getOldVO()`.

## [3.4.4] - 2026-10-09

### Alterado

- Skill `listener` ensina a aplicar a regra na entidade tipada sem apagar dados: explica por que `EntityMapper.fromVO` + `updateVO` anula as colunas fora do evento em `beforeUpdate` e traz o padrão `EntidadeDoEvento` (estado completo via `getOldVO` + `ModifingFields`, grava no VO só as colunas alteradas). Skill `test` mostra como testar listener com `DynamicVOPojo` e `ModifingFields` reais, verificando que coluna fora do evento fica intocada.

## [3.4.3] - 2026-10-08

### Corrigido

- Skill `listener` documenta os gotchas do `ModifingFields`: `getOldValue` de campo não alterado lê o VO do evento (não o valor anterior), `getNewValue` lança exceção, `getModifingFields`/`getOldVO` só valem em update, e `isModifingAny` substitui o `||` de `isModifing`. Skill `test` orienta usar `ModifingFields` real em vez de mock no teste de listener.

## [3.4.2] - 2026-10-08

### Corrigido

- Merge-on-root deixa de valer para tabela nativa que o projeto já estende por `<nativeTable>`/`<nativeInstance>` com `<field>` (projeto legado): campo novo nessa tabela segue o padrão existente (`ALTER TABLE` + `<field>` + `@Column` na entidade nativa), sem ser apontado como defeito. Tabela nativa que entra no projeto pela primeira vez continua por merge-on-root.

## [3.4.1] - 2026-10-07

### Alterado

- Indicador de projeto Addon Studio sai da status line, onde aparecia como aviso amarelo, e vira um `addon-studio` discreto em cinza no fim da linha de dica do prompt.

## [3.4.0] - 2026-10-07

### Adicionado

- No Claude Code, fora de projeto Addon Studio (sem o plugin Gradle `br.com.sankhya.addonstudio`), as skills e os sub-agents do plugin saem do contexto do modelo e do menu `/`: instalado no escopo do usuário, o plugin só aparece nos projetos do SDK.
- Ao gravar `.java` (e XML de `dbscripts/`/`datadictionary/`) em projeto Addon Studio, o modelo recebe aviso de cada violação de regra documentada nas skills — Java 8 estrito, JPA, `javax.inject`, SLF4J, imports errados do SDK, cabeçalho ISO-8859-1 —, com a skill de origem. Só avisa, não bloqueia.
- Status line mostra `addon-studio ativo` quando a sessão está num projeto Addon Studio.

### Alterado

- Hook de encoding roda inteiro no mod (`hooks/encoding.ts`): o `to-iso88591.sh` sai, e `Read` de arquivo fora de projeto addon deixa de abrir processo.
- Regras do `ADDON.md` em projeto sem init passam a ser injetadas pelo mod do plugin, sem depender de `sh` nem `python3`.

### Corrigido

- Regras do `ADDON.md` passam a ser injetadas também em sessão aberta num submódulo do addon (ex. `-vc`): o hook de início de sessão procura o plugin Gradle subindo até a raiz do projeto.
- Skill `jsp` documenta os valores aceitos em `nome_TYPE` do `QueryTag` e corrige o exemplo `CODPARC_TYPE = "I"`, que ligava o parâmetro como texto, para `"INTEGER"`.
- `Edit` em arquivo ISO-8859-1 deixa de trocar os acentos do trecho não editado por U+FFFD: o hook de encoding passa o arquivo para UTF-8 antes de `Read`/`Edit` e devolve para ISO-8859-1 depois.

## [3.3.0] - 2026-10-07

### Alterado

- Conversão automática para ISO-8859-1 após `Write`/`Edit` passa a rodar como mod (function hook `tool.call`) do Claude Code em vez de hook `PostToolUse` de comando; falha ao rodar o conversor agora chega ao modelo como aviso.

## [3.2.1] - 2026-10-05

### Alterado

- Organização em camadas volta a ser decisão do projeto: "controller fino, regra de negócio e acesso a dado em outra classe (ex.: service `@Component`)" passa de regra (`ADDON.md` e anti-pattern) a boa prática nas skills `controller`, `action-button`, `business-rule`, `callback`, `job` e `listener` e no sub-agent `controller-designer`.
- Descriptions de `listener`, `business-rule` e `test` reforçam o gatilho indireto (auditoria de status em documento nativo; teste de regra/cálculo do addon), e a do sub-agent `entity-architect` aponta campo novo em entidade nativa para `merge-on-root`.

### Corrigido

- Template `QueryTag` da skill `jsp` passa a ligar `isLimitedByMaxRows()` quando o resultado passa de `maxRows` — antes o teto cortava no JDBC e o flag nunca ficava `true`.
- Template `HTMLGadgetSetupTag` da skill `jsp` decodifica a resposta do `executeQuery` pelo charset do `Content-Type` — acento vindo do banco deixa de virar `�` em servidor com `-Dfile.encoding=ISO-8859-1`.

## [3.2.0] - 2026-10-03

### Adicionado

- Skill `merge-on-root`: campo novo em entidade nativa (Parceiro, Produto, Nota...) ou do addon via tabela de extensão com a mesma PK, fundida na tela e no registro da raiz por `@OneToOne` com `@ref-param[merge-on-root=true]` — dbscript, XML do dicionário (extensão e relação na raiz) e entidades Java no padrão do plugin, sem autoDD.

### Alterado

- Skills `data-dictionary`, `database` e `entity`, sub-agents `dbscript-builder` e `entity-architect` e o `README.md` deixam de ensinar coluna nova em tabela nativa (`ALTER TABLE` em `TGF*`, `<field>` em `<nativeTable>`, marcado como deprecated no `metadados.xsd`) e instância nova do addon sobre tabela nativa; o caminho passa a ser `merge-on-root`.
- Sub-agent `dbscript-builder` roda em `sonnet` em vez de `haiku` — o plugin usa só Opus e Sonnet.
- `@Controller` nunca acessa repository: o dado passa por um service `@Component`. A regra entra no `ADDON.md` (sempre ativa) e nas skills `controller`, `dependency-injection` e `repository`.
- Skill `controller` cataloga `@Service` como erro comum: é legado, endpoint é `@Controller` e service de negócio é `@Component`.
- Exemplos usam o prefixo genérico `PRX` no lugar de `TDC` em todas as skills, sub-agents e no `README.md`.
- Skill `job`: `@Transactional` sai do `onSchedule()` e vai para o método do service — com o `try/catch` do job, a transação no `onSchedule()` commitava escrita parcial. Lote item a item documentado com persistência por item em `REQUIRES_NEW`.
- Skill `entity`: sufixo `Enum` no nome da classe passa a ser opcional; obrigatório é o campo de opções ser `enum`.
- Skill `encoding` e `build` deixam de mandar converter à mão após cada `Write`/`Edit` — o hook do plugin já converte; a conversão manual fica para o que o hook não alcança.

### Corrigido

- Skill `action-button` explica o que `AUTOMATIC` (sessão + transação) e `MANUAL` (só sessão) entregam e alerta que, em `AUTOMATIC`, método de service `REQUIRES_NEW`/`NOT_SUPPORTED` escapa do rollback da ação.
- Skills `listener`, `before-load-listener`, `business-rule` e `callback` alertam que o hook já roda em sessão + transação: método de service `REQUIRES_NEW`/`NOT_SUPPORTED` chamado dali escapa do rollback da operação.
- Skills `controller` e `job` documentam o workaround da sessão JAPE: o EJB gerado do `@Controller`/`@Job` não abre `JapeSession`, então leitura via repository sem `@Transactional` no caminho falha com "Não existe uma sessão jape ativa." — `transactionType` não resolve. Leitura passa a levar `@Transactional`; `controller-designer` e `troubleshooter` alinhados.
- Exemplos e templates que ensinavam API inexistente ou errada: `<pastaNativa>` e `selectQuery` no dicionário, `EJBTransactionType.REQUIRES_NEW`, `@EmbeddedId` (JPA) no `entity-architect`, payload `{ $: valor }` em chamada a `@Controller` do addon, `sk-items`, `value=` em input standalone, `templateUrl` relativo que dá 404.
- Exemplos de dbscript criam a CHECK de `CHECKBOX`/`LISTA`, e o `<treeTable>` declara `defaultMask` e `maskName` (o schema exige os dois).
- Contradições entre skills, sub-agents e `ADDON.md`: logging com `@Log`, exceção tipada em `@BusinessRule`, JIT do Guice, callback sem herança, guardas de U+FFFD no `troubleshooter`, mock de `JapeRepository` no `test-writer`.
- Exemplos sem `resourceId` nativo concreto nem `package` que sugira layout de projeto.

## [3.1.5] - 2026-09-23

### Corrigido

- Hook de encoding: com o plugin instalado, ele convertia para ISO-8859-1 qualquer `.java`/`.xml`/`.kt`/`.properties` editado na máquina, inclusive de projetos que não são Addon Studio. Agora só converte arquivo sob uma raiz cujo `build.gradle`/`build.gradle.kts` aplica o plugin `br.com.sankhya.addonstudio` — a subida na árvore mantém o módulo `-vc`, que não aplica o plugin, coberto pela raiz.

## [3.1.4] - 2026-09-23

### Alterado

- Skill `value`: o limite de 50 caracteres do `description` no `parameter.xml` passa a dizer de onde vem (`TSIPAR.DESCRICAO`, `VARCHAR2(50)`) e quando estoura — a instalação passa, porque o parâmetro só vive dentro do addon até alguém alterá-lo nas Preferências do ERP; é a gravação na `TSIPAR` que falha, na mão do usuário final.

## [3.1.3] - 2026-09-08

### Adicionado

- Skill `sankhya-js` documenta `CrudUtils.find`: assinatura completa (`entityName` = instância do dicionário, `fields` como array ou lista separada por vírgula, `criterio` só de igualdade, `findOne`, `literalCriteria`, `orderBy`, `options`), o retorno já desembrulhado do `$` e o fato de todo valor voltar como String — inclusive de campo numérico. Sem isso, a saída para ler dois campos de uma entidade na tela era criar `@Controller` + DTOs + mapper, e a herança de valor acabava no `save`, com campo obrigatório em branco até gravar; virou o anti-pattern 15 da skill.

## [3.1.2] - 2026-09-08

### Corrigido

- Skills `controller` e `sankhya-js`: o envelope de resposta do `@Controller` estava documentado com um nível a menos. O DTO retornado fica em `responseBody.body` — o processador gera `jsonResponse.add("body", gson.toJsonTree(response))` —, e quem seguia a `controller` lia `responseBody.<campo>` e recebia `undefined` sem erro. Corrigidos o exemplo de JSON, os exemplos de consumo e os templates de `ServiceProxy`/dataset; o erro tratado por `@ControllerAdvice` passa a ser documentado em `responseBody.error` com `status "0"`, distinto do erro sem handler, que só traz `statusMessage`.

## [3.1.1] - 2026-09-07

### Corrigido

- Skill `callback`: a seção 7 ensinava classe abstrata + uma subclasse por evento — padrão que nem compila, porque o build valida `ICustomCallBack` nos supertipos diretos da classe anotada. Agora são duas classes independentes, cada uma `implements ICustomCallBack`, com a lógica comum no service injetado; os exemplos deixam de carregar domínio de vertical.
- Roteamento: a `description` do `callback` passa a ceder ao `business-rule` liberação, bloqueio e aprovação por limite de crédito, inclusive quando o dev fala em impedir o faturamento do pedido — o faturamento do `callback` é só o gancho `PROCESS_BILLING` do lote do portal. Na esteira de disparo, a confiança do eixo indireto do `business-rule` volta de 78 para 90 e a do `listener` de 78 para 85.

## [3.1.0] - 2026-09-07

### Adicionado

- Skill `callback` documenta `@Callback`/`ICustomCallBack`: o mapa de `CallbackEvent` por tela (`PROCESS_CONFIRMATION` = Central de Vendas, `CONFIRMATION` = Portal de Vendas), as chaves e tipos do `Map` de cada evento — incluindo `bregras` minúsculo na confirmação contra `bRegras` no `INSERTION` —, o padrão classe base + uma subclasse por evento para valer nas duas telas, o `AFTER` que dispara também quando a confirmação falhou (`error`), a ausência de `AFTER` em `PROCESS_BILLING` e o retorno descartado de `call`.
- Skill `business-rule` passa a apontar `callback` pelo nome nos quatro pontos em que já recomendava `@Callback`.

## [3.0.2] - 2026-09-07

### Corrigido

- Skill `repository` documenta os imports de paginação (`Page`/`Pageable` em `...pagination`, `PageRequest`/`Sort`/`Direction` em `...pagination.impl`) e registra que `Page<T>` não expõe total — paginação é por cursor (`hasNext`/`isLast`), rodapé com contagem exige `COUNT` próprio. Erros comuns passam a cobrir `Pageable.of(...)` e `getTotalElements()`.

## [3.0.1] - 2026-09-03

### Adicionado

- Skill `data-dictionary` documenta o teto de `TRDCON.NOME` (`VARCHAR2(50)`) que faz um item de menu sem `resourceId` derrubar o carregamento do add-on inteiro: as duas formas do `NOME` gravado (`resourceId` puro vs. `<domain>.<id>`), o orçamento do `id` quando falta o atributo, a cadeia `ORA-12899` → `DataDictionaryInsertException` → `ModuleBootLoaderException`, e o aviso de que base de desenvolvimento com a coluna em 60 mascara a falha no `deployAddon` local. Skill `jsp` aponta para a regra ao registrar a tela no menu.

### Alterado

- Exemplos de menu das skills `data-dictionary` e `jsp` passam a declarar `resourceId` em todo nó (`<ui>`, `<folder>`, `<dynamicForm>`, `<dynamicTreeView>`, `<dashboard>`), com o mesmo valor do `id` — o atributo é opcional no XSD e obrigatório na prática.

## [3.0.0] - 2026-09-01

### Adicionado

- Skill `jsp` cobre ilha AngularJS dentro de um `.jsp`: subir `angular` + `snk.js` sem o `Html5Launcher` para usar `ServiceProxy`, `MessageUtils`, `SanPopup` e `SkWorkspace` numa tela server-side — com os 8 scripts na ordem, as 5 globais que o launcher injetava, a ordem de CSS, o fecho de módulos, o bootstrap manual com gate de i18n, template pronto e a tabela sintoma → causa dos erros que apontam para o lugar errado.

### Alterado

- Descriptions desambiguam pedidos indiretos que empatavam entre duas skills: formulário que envia para endpoint do addon (`sankhya-js`, não `data-dictionary`/`jsp`), erro de deploy que nomeia o componente que o Guice não criou (`dependency-injection`, não `troubleshooter`), "listar/paginar X" sem rota (`repository`, não `controller`) e arredondar/formatar sem citar tela (`sankhya-utils`, não `sankhya-js`).
- Sub-agent `entity-architect` lista a cadeia completa da feature nos próximos passos: repository, service, controller, testes, tela (`<dynamicForm>` ou HTML5) e build.
- Template `ADDON.md` passa a morar em `skills/init/assets/` — `/addon-studio:init` e o hook `SessionStart` leem de lá; nada muda para o projeto consumidor.

### Removido

- Skill `addon-studio` removida: tudo que ela carregava já vive no `docs/ADDON.md` (regras universais, always-on), nas skills focadas (`entity`, `database`, `data-dictionary` para naming e tipos) e no sub-agent `entity-architect` (feature end-to-end). Invocar `/addon-studio:addon-studio` deixa de existir; as demais skills e agents não citam mais a skill para regras universais — os sub-agents apontam para o `docs/ADDON.md` do projeto (ou o template do plugin, quando `init` não rodou).

## [2.22.0] - 2026-09-01

### Adicionado

- Skill `jsp` cobre telas `.jsp` do add-on de ponta a ponta: instalação da taglib `sankhyaUtil` (TLD, `QueryTag`, `HTMLGadgetSetupTag`), registro no menu, carga de dados por `<snk:query>` ou `executeQuery`, navegação com `openApp`/`openLevel` e templates prontos para copiar — incluindo o que muda ao portar um gadget do Dashboard nativo.
- Esteira de auditoria de disparo cobre catálogo com número ímpar de skills: com 25, três skills ficavam sem um dos três eixos e a fórmula de lotes as deixava de fora do teste.

### Alterado

- Skill `sankhya-js` declara que painel/dashboard denso de leitura e tela `.jsp` pertencem à skill `jsp`, desambiguando o roteamento entre as duas.

## [2.21.1] - 2026-08-19

### Alterado

- README reorganizado com instalação, primeiros passos, uso e atualização separados para Claude Code e Codex CLI, além do catálogo de skills agrupado por domínio.

### Corrigido

- Skill `init` cria o `CLAUDE.md` só com o import `@docs/ADDON.md`, sem seção de customizações com placeholder — a seção vazia induzia o agente a preencher regras já documentadas no projeto.
- Releases incluem instaladores `sh` e PowerShell com `--claude`/`--codex` para configurar o provider inteiro sem copiar TOMLs à mão nem alterar o projeto; customização local só é substituída com `--force`/`-Force`.

## [2.21.0] - 2026-08-18

### Adicionado

- Permite instalar manualmente no Codex CLI os seis especialistas, com roteamento e permissões equivalentes documentados.

## [2.20.0] - 2026-07-31

### Adicionado

- Hook `SessionStart` injeta as regras sempre-ativas (Java 8, ISO-8859-1, JAPE, Guice) em projeto que ainda não rodou `/addon-studio:init` — sem isso, skill focada dispara mas o código sai fora da regra. Silencioso fora de projeto Addon Studio.
- Esteira `tools/skill-trigger-audit`: mede se cada skill dispara sem âncora no projeto, com 3 cenários por skill (óbvio, indireto, negativo) e histórico de runs comparáveis.

### Alterado

- 20 skills ganham gatilho em linguagem de dev, não só nome de símbolo: `test` (regressão, travar comportamento antes de refatorar), `job` ("de madrugada", "sem intervenção", lote), `dependency-injection` (texto do erro de binding, costura entre camadas), `value` ("liga-desliga", "sem redeploy"), `database` (`ALTER TABLE`, índice, seed), `macros` (`NVL`, `SYSDATE`, `TRUNC`), `encoding` (acento embaralhado, caractere inválido), `data-dictionary` ("virar tela de cadastro", campo obrigatório, menu), `action-button` (marcar registros na grade e clicar), `before-load-listener` (empresa do usuário logado, sem depender de quem chama), `build` (servidor local com versão antiga), entre outras.
- Pares que competiam agora se excluem por nome na própria `description`: `listener` ↔ `business-rule`, `mapstruct` ↔ `type-adapter`, `data-dictionary` ↔ `sankhya-js`, `sankhya-utils` ↔ `sankhya-js`, `action-button` ↔ `job`/`sankhya-js`, `repository` ↔ `controller`, `controller` ↔ `retrofit`.
- `controller` assume a pergunta "como invoco esse endpoint" (URL `serviceName`/SP, Postman, curl), que antes não tinha dono.
- `data-dictionary` e `sankhya-js` abrem com o critério de decisão em vez do inventário de tags/componentes, e cada uma declara um sinal observável: tela sem pasta em `webapp/html5/` é do dicionário; tela que chama endpoint do addon é HTML5. `data-dictionary` é o dono default de label/texto de tela quando o dev não cita o caminho.
- `addon-studio` responde de entrada que o esqueleto do projeto vem do tooling Sankhya — nenhuma skill cria `build.gradle` do zero — e oferece `/addon-studio:init` em projeto sem `docs/ADDON.md`.
- `listener`, `controller`, `database` e `data-dictionary` passam a declarar cada um o seu recorte de "campo obrigatório": campo da tabela em qualquer origem de gravação, payload do endpoint, `NOT NULL` da coluna e obrigatório na tela.
- `ADDON.md` do `init` enxuga de 29 para 20 linhas: sai a seção de roteamento (as `description` roteiam sozinhas) e a tabela de delegação a sub-agents (duplicava a `description` deles); ficam só as regras sempre-ativas, que nenhuma `description` consegue carregar.
- `MUST BE USED` dos sub-agents deixa de capturar pedido de artefato único: `troubleshooter` sai de erro com causa conhecida, `test-writer` de teste de um arquivo, `entity-architect` e `dbscript-builder` param de disputar o mesmo pedido, `controller-designer` devolve `@ControllerAdvice` isolado para a skill.

### Corrigido

- `init` deixa de atrair "cria o projeto do zero" e de colidir com o `/init` embutido do Claude Code; `build` idem para esqueleto de projeto.
- `entity` avisa que renomear/adicionar coluna em entidade publicada arrasta `dbscripts/` e `datadictionary/`.

## [2.19.0] - 2026-07-27

### Adicionado

- Skill `sankhya-js` ganha `references/ui-components.md`: catálogo dos componentes genéricos que faltavam — overlay e feedback (`WaitWindow`, `SnackbarService`/`sk-snackbar`, `sk-popover`, `sk-help-tip`, `TooltipBuilder`, `sk-dropdown`), layout (`sk-scroll-container`, `sk-accordion`, `sk-divider`, `sk-loading-panel`, `sk-work-box`), listas (`sk-list`, `sk-entity-card`, `sk-btn-novo`) e comportamento (`sk-draggable`, `sk-resizable`, `sk-sortable`).
- Skill `sankhya-js`: 10 armadilhas dos componentes de UI — `WaitWindow` é singleton e sem `close()` no `finally` trava a tela, `SnackbarService` monta os atributos com aspas simples (apóstrofo na mensagem quebra a expressão), `sk-entity-card` e `sk-resizable` usam binding `=` onde parece `@` (`sk-entity-name="'Parceiro'"`), `sk-scroll-container` não cria área rolável, tooltip `scrollable` exige `placement: 'bottom'` e o evento dos handlers do `sk-list` é jqLite (`event.originalEvent.dataTransfer`).
- Skill `sankhya-js` documenta os componentes de apoio da grade: `sk-rows-counter` (contador ligado ao dataset, com o pop de cancelar paginação em background), `sk-grid-config` (colunas visíveis, atrás da autorização `ACCESS_CONTROL_CONFIG_GRID`) e `GridStatistics.openGridStatistics(datagrid)` (soma, média, maior e menor das colunas numéricas visíveis).
- Skill `sankhya-js` documenta i18n no template: os filtros `| i18n` (framework) e `| translate` (angular-translate) e as diretivas `sk-i18n` — que traduz conteúdo, `tooltip`, `title`, `placeholder` e qualquer atributo prefixado com `@i18n:` — e `sk-translate`, com `sk-translate-exp`, `sk-translate-attr`, `sk-translate-values` e `sk-remove-end-colon`.
- Skill `sankhya-js`: chave i18n inexistente não lança — o `$translate` devolve a própria chave, então o sintoma é a tela exibindo `Modulo.lblAlgumaCoisa`.
- Skill `sankhya-js` ganha `references/utils.md`: assinaturas dos utilitários do módulo `snk.core.util` que a tela injeta direto — `StringUtils`, `NumberUtils`, `DateUtils` + `DateUtilsConstants`, `ArrayUtils`, `ObjectUtils`, `SkConstants` (`KEY_CODE`, eventos, operadores SQL), `Base64`, `UrlUtils`, `SqlUtils`, `SessionFileUpload`, `ClipboardUtils`, `UidGenerator` e `AngularUtil`. Antes eram menções de passagem sem contrato, então o agente reescrevia null-check, formatação de data e cláusula `IN` na mão.
- Skill `sankhya-js`: 10 armadilhas dos utilitários — `StringUtils.toBoolean` só aceita `'true'`/`'s'`, `ArrayUtils.findWhere` sempre devolve `undefined` (itera a própria variável no `for...in`), `ObjectUtils.clone` é raso e devolve string para `Date`, `Base64.encode(x)` não aplica UTF-8 (a segunda definição sobrescreve a primeira), `AngularUtil.timeout` não dispara digest, `SqlUtils.buildINClause` devolve a cláusula sem o primeiro campo e `DateUtils.getToday()` zera a hora.
- Skill `sankhya-js` documenta os ~30 inputs da família `FieldBinder`, não só os 5 anteriores: índice de qual componente usar por tipo de dado e uma seção por input com os atributos próprios — `sk-text-area`, `sk-masked-input`, `sk-url-input`, `sk-rich-text`, `sk-code-editor`, `sk-number-input`, `sk-numeric-stepper`, `sk-rate-input`, `sk-date-input`, `sk-time-input`, `sk-date-period-input`, `sk-datepicker`, `sk-multi-combo`, `sk-radio-input`, `sk-checkbox-list`, `sk-select-distinct-input`, `sk-typeahead-input`, `sk-cgc-cpf-input`, `sk-cep-input`, `sk-phone-input`, `sk-file-input`, `sk-file-input-multi`, `sk-image-input`, `sk-color-picker` e `sk-search-input`.
- Skill `sankhya-js`: `sk-file-input` grava no campo a chave de sessão `$file.session.key{<fileKey>}` — o binário é resolvido no backend, e `sk-name-as-value` troca isso pelo nome do arquivo.
- Skill `sankhya-js`: 11 armadilhas novas dos inputs — `sk-focus-out` é `&` em uns componentes e `=` em outros, `sk-radio-input` chama um `onFocusOut` que não existe no scope (`TypeError` no blur) e foca o `<label>`, `sk-align` é inerte no `sk-date-input` (chave duplicada no template), `sk-rate-input` não tem `sk-enabled`, `sk-multi-combo`/`sk-checkbox-list` mutam os arrays recebidos, `sk-precision` default `0` não formata decimais, `NumberUtils.stringToNumber('1.234')` devolve `1.234` e `sk-search-input` sinaliza o filtro limpo por `sk-cancel-search`, não por `sk-change`.
- Skill `sankhya-js` documenta `PopUpParameter` — popup de formulário sem `.tpl.html`/`.controller.js` nem registro no `launcher/<Tela>.body`: os builders por tipo de campo, `openPopUp` para campos vindos do backend, o `.show().result` (a instância não é thenable) e a tabela de decisão contra `MessageUtils`, `SanPopup.open` e `sk-form`.
- Skill `sankhya-js`: armadilhas do `PopUpParameter` — campo obrigatório vazio lança exceção em vez de rejeitar a promise, `showBtnDesconsiderar` resolve com valores sentinela (`-9999`, `'01/01/1800'`, `'>:-:<'`) que não devem chegar ao backend, o bind do Enter nunca é desfeito e `.options({...})` substitui o objeto inteiro de opções.

### Corrigido

- Skill `sankhya-js`: o exemplo de "use o util do framework" em `code-quality.md` chamava `DateUtil.format(d, 'dd/MM/yyyy')` — serviço inexistente e formato inválido em moment (`dd` é dia da semana, `yyyy` não é token). Agora é `DateUtils.formatDate(d, DateUtilsConstants.DEFAULT_DATE_FORMAT)`.
- Skill `sankhya-js`: o gotcha de `current-step` do `sk-wizard` dizia que a busca por título "só funciona" em certo caso — o `ArrayUtils.findWhere` por trás nunca acha nada, então o atributo não navega em cenário nenhum; a saída é `SkWizardHandler.wizard('nome').goTo(...)`.

## [2.18.2] - 2026-07-27

### Adicionado

- Skill `sankhya-js` documenta `dynaform.getNavigatorAPI()` — único caminho para esconder botão CRUD de tela de dynaform, já que o `sk-navigator` é interno ao template e nem `sk-dynaform` nem `<dynamicForm>` têm atributo para isso: as chaves de `navigatorOptions` com defaults, o encadeamento getter/setter e a distinção de `dynaform.navigatorApi` (o `SkNavigatorController` do `sk-api`).
- Skill `sankhya-js`: armadilhas do navigator do dynaform — a barra fixa (`sk-fixed-bar`) não recebe remove/refresh/cancel/save, e os `sk-show-*` são `AND` com o `toolBarManager` do Helper de backend (exceto `showAddButton`/`showEditButton`), então a API só esconde e nunca força aparecer.
- Skill `sankhya-js` documenta `sk-taskbar` + `sk-navigator-options` como toolbar sobre dataset sem dynaform.
- Skill `sankhya-js`: `ObjectUtils.isImplementorOf` lança quando o objeto não declara todos os métodos da interface como own property — vale para as 12 interfaces do framework, com a saída via `ObjectUtils.implements`.

### Corrigido

- Skill `sankhya-js` marca `interceptNavigator`, `interceptDynaform` e `interceptPersonalizedFilter` do `IDynaformInterceptor` como código morto — declarados na interface, nunca chamados; dos 7 métodos, só 4 rodam.
- Skill `sankhya-js` corrige o escopo de `show-crud="false"` no `sk-navigator`: também esconde salvar/descartar/atualizar e **não** esconde a navegação.
- Skill `sankhya-js` deixa de orientar interceptor com "pelo menos os métodos que pretende usar" — implementação parcial derruba a tela no init.
- Skill `sankhya-js` corrige a guarda do `Ctrl+F` do `sk-navigator`: `isInsideDynaform` nunca é atribuído; quem controla é `sk-enable-search-fields`.

## [2.18.1] - 2026-07-26

### Corrigido

- Skill `data-dictionary`: PK automática (`sequenceType="A"`) passa a ser o default explícito para tabela nova do addon — config, log, registro e tabela de apoio incluídos. `"M"` fica restrito a PK composta só de FKs, código de negócio externo ou espelho de chave nativa, com o sintoma nomeado (`ORA-01400` ao gravar pela tela).
- Skill `data-dictionary`: exemplos de `sequenceType="M"` deixam de usar tabela de configuração — era o trecho copiado para tabelas que deveriam ter PK automática; o caso manual agora é tabela de vínculo com PK composta de FKs.
- Skill `database`: seed de dados iniciais deriva a PK de `MAX(<PK>)+1` e testa idempotência pela chave de negócio, em vez de fixar chave literal que disputa a sequência do framework; registro único de configuração não é semeado. DDL da PK sem `IDENTITY`/`CREATE SEQUENCE`.
- Skill `entity`: PK automática documentada como default, com a consequência no código — não setar a PK antes do `save` num insert.
- Sub-agents `entity-architect` e `dbscript-builder`: `sequenceType` deixa de ser pergunta aberta ao dev (assume `"A"`) e PK literal em seed entra nos anti-patterns.
- Sub-agent `addon-reviewer`: PK manual em tabela de config/log/apoio e seed com PK literal passam a ser blockers de revisão.

## [2.18.0] - 2026-07-25

### Adicionado

- `CHANGELOG.md` e `CLAUDE.md` na raiz: fluxo de contribuição, política de versionamento e checklist de corte de release.
- Licença MIT: arquivo `LICENSE`, badge e seção no `README.md`.
- `ADDON.md`: regra always-on de que a skill é fonte de verdade da API e nunca da arquitetura — pacotes, camadas e design seguem o que já existe no projeto; sem precedente, o agente pergunta.

### Alterado

- `plugin.json`: `license` de `UNLICENSED` para `MIT`.
- Skill `controller`: seção nova fixa a entidade `@JapeEntity` como o objeto que atravessa controller → service; modelo de domínio separado da entidade vira decisão explícita do projeto, não default de CRUD.
- Skills `controller` e `mapstruct`: exemplos nomeiam a entidade no lugar de `MeuDomain`/`MeuDomainObj` — tipos que a skill nunca definia e que o agente lia como terceiro modelo.
- Skill `controller`: convenção de service passa a ser `<Feature>Service` com métodos nomeados (`PedidoService.criar`), em vez de uma classe por endpoint com `execute()` único.
- Skill `dependency-injection`: interface só quando há polimorfismo real — implementação única injeta a classe concreta.
- `README.md`: badge de release passa a ser dinâmica (lê a última release), texto restaurado com acentuação, seção "Contribuindo" apontando para o fluxo de PR.

### Corrigido

- Skills `retrofit` e `action-button`: exemplos declaravam `package` do projeto consumidor (`...infrastructure.integration.*`), fazendo o agente inferir Clean Architecture como layout padrão do addon.
- Skill `dependency-injection`: interface Guice descrita como "Port", vocabulário de arquitetura hexagonal em texto neutro.
- Skill `mapstruct`: exemplo de injeção resolvia a chamada dentro do controller (`// ... logica ...`), contradizendo a regra de controller sem regra de negócio.
- `README.md`: sub-agent `troubleshooter` estava documentado como `haiku` — o agent declara `model: sonnet`.
- `README.md`: descrição do hook de encoding não mencionava o abort em `U+FFFD` (comportamento desde a 2.15.0); skill `encoding` também cobre `.properties`.

## [2.17.0] - 2026-07-25

- Skill `sankhya-js`: telas HTML5 do módulo `-vc` (AngularJS 1.x).

## [2.16.0] - 2026-07-25

- Skill `sankhya-utils`: utilitários `com.sankhya.util`.

## [2.15.0] - 2026-07-24

- Hook de encoding aborta quando o acento já foi destruído (U+FFFD) em vez de mascarar a perda.

## [2.14.0] - 2026-07-20

- Enum `Transactional.TxType` documentado nas skills `controller` e `job`.

## [2.13.1] - 2026-07-14

- Tipo decimal mapeado como `FLOAT`, alinhado às tabelas nativas.

## [2.13.0] - 2026-07-14

- Skill `database` gera `CHECK` constraints para campos `LISTA`/`CHECKBOX`.

## [2.12.1] - 2026-07-14

- Itens do `metadados.xsd` que estavam omitidos na skill `data-dictionary`.

## [2.12.0] - 2026-07-04

- Skill `listener`: `@Listener`/`PersistenceEventAdapter`, eventos CRUD de persistência + DI Guice.

## [2.11.1] - 2026-07-04

- Review completo: APIs validadas contra os jars, roteamento de skills/agents, hook de encoding.

## [2.11.0] - 2026-07-04

- Guice/`BindingAlreadySet` (máximo um `@Component` por interface); skill `value` — `Provider<T>` congela após o primeiro `get()`, feature flag togglável via `MGECoreParameter` + `parameter.xml`.

## [2.10.0] - 2026-06-16

- Regra always-on "API do SDK = skill, não jar"; versão do SDK removida da documentação.

## [2.9.1] - 2026-06-12

- Assinaturas das skills corrigidas contra os jars do SDK.

## [2.9.0] - 2026-06-02

- Roteamento de skills via `description`; `ADDON.md` enxuto (só regras always-on).

## [2.8.0] - 2026-06-01

- Skill `before-load-listener`: `@BeforeLoadListener`/`FinderListener`.

## [2.7.0] - 2026-05-29

- Skill `init` cria `docs/ADDON.md` em vez da raiz; skill `retrofit` (integração HTTP externa).

## [2.6.0] - 2026-05-25

- Skill `retrofit`: Retrofit + Moshi + OkHttp.

## [2.5.0] - 2026-05-20

- Skill `/addon-studio:init`: `ADDON.md` + `@import` no `CLAUDE.md` do projeto consumidor.

## [2.4.3] - 2026-05-12

- Acentos permitidos em `<description>` e `UITabName`.

## [2.4.2] - 2026-05-12

- `<description>` própria passa a ser exigida em `<table>`.

## [2.4.1] - 2026-05-12

- Tipo Oracle do checkbox como `VARCHAR2(1)`.

## [2.4.0] - 2026-05-10

- `ResultSetMethods`, `ParamMatrix` e delegação proativa de sub-agents.

## [2.3.2] - 2026-05-10

- Sintaxe `@Parameter(name = ...)`; clarificação de campos opcionais/obrigatórios.

## [2.3.1] - 2026-05-09

- Template `CLAUDE.md` descobrível via `assets/` da skill.

## [2.3.0] - 2026-05-09

- Triggers de audit/refactor, fingerprint do SDK, cross-skill discovery e sentinela de `treeTable`.

## [2.2.1] - 2026-05-09

- Reforço de `CODIGOPAI` como nome fixo do framework.

## [2.2.0] - 2026-05-09

- Cobertura do schema `metadados.xsd` + cleanup.

## [2.1.0] - 2026-05-09

- 6 sub-agents especialistas.

## [2.0.0] - 2026-05-09

- Reestruturação multi-skill seguindo a spec de Agent Skills.

## [1.6.4] - 2026-05-07

- Campo `repository` do `plugin.json` como string.

## [1.6.3] - 2026-05-07

- Convenção de nomenclatura parametrizada por projeto (`<PRX><MOD3><CTX>`).

## [1.6.2] - 2026-05-07

- `source` do `marketplace.json` corrigido para `git-subdir`.

## [1.6.1] - 2026-05-06

- `description` do `SKILL.md` reduzida para <= 1024 caracteres.

## [1.6.0] - 2026-05-06

- Layout multi-plugin (`plugins/<nome>/`).

## [1.5.0] - 2026-05-06

- Instalação documentada para repositório privado.

## [1.4.0] - 2026-05-05

- Ajustes de conteúdo das instructions.

## [1.3.0] - 2026-05-02

- 7 novas instructions + fixes.

## [1.2.0] - 2026-04-30

- Hook `PostToolUse` de encoding ISO-8859-1 via plugin.

## [1.1.0] - 2026-04-30

- Regra de encoding ISO-8859-1 para `.java`, `.xml` e `.kt`.

## [1.0.0] - 2026-04-29

- Versão inicial do plugin `addon-studio`.

[Não publicado]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.9...HEAD
[3.5.9]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.8...v3.5.9
[3.5.8]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.7...v3.5.8
[3.5.7]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.6...v3.5.7
[3.5.6]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.5...v3.5.6
[3.5.5]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.4...v3.5.5
[3.5.4]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.3...v3.5.4
[3.5.3]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.2...v3.5.3
[3.5.2]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.1...v3.5.2
[3.5.1]: https://github.com/snk-devcenter/addon-studio/compare/v3.5.0...v3.5.1
[3.5.0]: https://github.com/snk-devcenter/addon-studio/compare/v3.4.6...v3.5.0
[3.4.6]: https://github.com/snk-devcenter/addon-studio/compare/v3.4.5...v3.4.6
[3.4.5]: https://github.com/snk-devcenter/addon-studio/compare/v3.4.4...v3.4.5
[3.4.4]: https://github.com/snk-devcenter/addon-studio/compare/v3.4.3...v3.4.4
[3.4.3]: https://github.com/snk-devcenter/addon-studio/compare/v3.4.2...v3.4.3
[3.4.2]: https://github.com/snk-devcenter/addon-studio/compare/v3.4.1...v3.4.2
[3.4.1]: https://github.com/snk-devcenter/addon-studio/compare/v3.4.0...v3.4.1
[3.4.0]: https://github.com/snk-devcenter/addon-studio/compare/v3.3.0...v3.4.0
[3.3.0]: https://github.com/snk-devcenter/addon-studio/compare/v3.2.1...v3.3.0
[3.2.1]: https://github.com/snk-devcenter/addon-studio/compare/v3.2.0...v3.2.1
[3.2.0]: https://github.com/snk-devcenter/addon-studio/compare/v3.1.5...v3.2.0
[3.1.5]: https://github.com/snk-devcenter/addon-studio/compare/v3.1.4...v3.1.5
[3.1.4]: https://github.com/snk-devcenter/addon-studio/compare/v3.1.3...v3.1.4
[3.1.3]: https://github.com/snk-devcenter/addon-studio/compare/v3.1.2...v3.1.3
[3.1.2]: https://github.com/snk-devcenter/addon-studio/compare/v3.1.1...v3.1.2
[3.1.1]: https://github.com/snk-devcenter/addon-studio/compare/v3.1.0...v3.1.1
[3.1.0]: https://github.com/snk-devcenter/addon-studio/compare/v3.0.2...v3.1.0
[3.0.2]: https://github.com/snk-devcenter/addon-studio/compare/v3.0.1...v3.0.2
[3.0.1]: https://github.com/snk-devcenter/addon-studio/compare/v3.0.0...v3.0.1
[3.0.0]: https://github.com/snk-devcenter/addon-studio/compare/v2.22.0...v3.0.0
[2.22.0]: https://github.com/snk-devcenter/addon-studio/compare/v2.21.1...v2.22.0
[2.21.1]: https://github.com/snk-devcenter/addon-studio/compare/v2.21.0...v2.21.1
[2.21.0]: https://github.com/snk-devcenter/addon-studio/compare/v2.20.0...v2.21.0
[2.20.0]: https://github.com/snk-devcenter/addon-studio/compare/v2.19.0...v2.20.0
[2.19.0]: https://github.com/snk-devcenter/addon-studio/compare/v2.18.2...v2.19.0
[2.18.2]: https://github.com/snk-devcenter/addon-studio/compare/v2.18.1...v2.18.2
[2.18.1]: https://github.com/snk-devcenter/addon-studio/compare/v2.18.0...v2.18.1
[2.18.0]: https://github.com/snk-devcenter/addon-studio/compare/v2.17.0...v2.18.0
[2.17.0]: https://github.com/snk-devcenter/addon-studio/releases/tag/v2.17.0
