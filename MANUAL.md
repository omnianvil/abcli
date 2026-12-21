# abcli — manual

The developer CLI for teams building on OmniAnvil. This is the reference: what each verb is for, what it
actually protects, and the traps that cost somebody a day.

**abcli is a tool you run, not a library you vendor.** It ships as a **closed, per-architecture binary** —
there is no wheel, no source tree, and you never need either to use it. A copy of a tool is a fork of it.

---

## Install

Grab the binary for your architecture from [Releases](../../releases/latest), verify it, and put it on your
`PATH`:

```bash
ARCH=$(uname -m | sed 's/aarch64/arm64/;s/x86_64/amd64/')
gh release download --repo omnianvil/abcli --pattern "abcli-linux-$ARCH*" --clobber
sha256sum -c "abcli-linux-$ARCH.sha256"          # never skip this
chmod +x "abcli-linux-$ARCH" && sudo mv "abcli-linux-$ARCH" /usr/local/bin/abcli

abcli --version
```

That is the *global* install — enough to bootstrap. **What actually governs a repo is its pin.**

---

## `abcli pin` — one abcli per repo, not one per developer

```bash
abcli pin                      # what does THIS repo pin?  (and is it behind?)
abcli pin --latest             # pin the newest release   (writes .abcli.lock, and points .abcli/bin/abcli at it)
abcli pin --version 0.5.7      # pin an exact version
abcli pin install              # materialize the pinned binary for this arch
abcli pin lag [--json]         # is this repo behind the latest release?
```

`.abcli.lock` is committed. It carries the version **and the sha256**, so:

- ten app repos move independently — one repo upgrading cannot drag the others;
- **your global install can never silently change what a repo's gate enforces.** Whoever runs `abcli check`
  in this repo — you, the hook, CI, a teammate on a different laptop — runs *the same* gate.

`abcli pin install` fetches the pinned binary into a git-ignored cache and **verifies it against the lock's
sha256**. The lock is the pin; the cache is disposable. CI bootstraps from the lock, so **CI needs no token
and cannot be tricked into running a different gate than yours.**

### A pin that goes stale is a gate that goes blind

The pin's strength is also its trap: **a pinned gate is a frozen gate.** Your repo does not see a new rule
until you bump, and nothing used to tell you the pin had aged — one app shipped for weeks blind to a verb
three releases newer, and only found out by running `abcli pin --latest` on a hunch.

So `abcli pin` (and the `pin install` your CI already runs) compares your lock against the latest release
and says so:

```
⚠️  pin is BEHIND — this repo pins abcli v0.5.13, latest is v0.5.29. The gate enforces the v0.5.13 rules;
    newer verbs/checks are invisible here until you bump.
```

It **never fails** — a stale pin exits 0, always. Reproducibility is the whole point of pinning, and a tool
that broke your build over a rule you never opted into would be a tool you were right to distrust. It only
tells you. And if it cannot reach the release feed it says *that*, rather than reassuring you.

### `abcli ci-install` — the CI step, emitted and not copied

```bash
abcli ci-install            # the bash step, to stdout
abcli ci-install --yaml     # wrapped as a ready-to-paste GitHub Actions step
```

It emits a step that resolves **this repo's pinned** abcli (`.abcli.lock`), fetches it when absent,
**verifies the sha256**, and puts it on the PATH as `abcli`. Nothing but `bash`, `curl` and
`sha256sum` — and **no token**: the release repo is public.

**It is byte-for-byte the same resolver the pre-commit hook runs**, and that is the whole point. A
consumer's CI once ran a *vendored working copy* of the checker — no pin, no version — while everyone
else ran the signed binary. Eight of the nine rules matched. The ninth told whoever read the CI message
to do the opposite of what the real rule wanted. **The same command, the same rule, two programs.**

Which is also why this is a verb and not a snippet in a README: a snippet is copied, and a copy is a
fork that ages on its own.

One difference from the hook, deliberate: **in CI an unpinned repo REFUSES** (exit 1). The hook only
warns — blocking someone's commit because the repo owner has not pinned yet taxes the wrong person —
but a warning in a CI log is read by nobody and blocks nothing, and an unpinned CI gate is the exact
defect this mechanism exists to kill.

---

---

## The gate


### `abcli docs personas` — a lista, do sítio onde ela é declarada

```bash
abcli docs personas --json     # ["user","admin","implementation","dev"]  (UMA linha)
abcli docs personas            # uma por linha, para olhos
```

Existe para apagar um acoplamento por cópia à mão: um gate de CI trazia a lista escrita, com um
comentário *"kept in sync with docs_cmd.py"* — e **uma cópia mantida por um comentário não é mantida
por nada.** Nem o interpretador a acusa.

**Consome o `--json`, não o outro.** Com `json.loads(check_output(...))` uma saída malformada
**rebenta**. Com `.splitlines()` sobre a forma humana, uma linha vazia ou um aviso de depreciação
entra em silêncio e vira uma persona — e o teu gate passa a validar uma audiência que não existe, sem
erro nenhum.

### Os quatro códigos de saída — e o que um CI faz com eles

```
0  varreu e está limpo
1  varreu e VIOLOU
2  mal configurado (nenhuma regra empacotada)
3  NÃO CONSEGUI VERIFICAR — uma regra rebentou, ou não encontrou ficheiro nenhum
```

**Um CI que trate `!= 0` como «violou» vai acusar pessoas por um `3`.** O `3` não acusa ninguém: quer
dizer que o portão não correu, não que falhaste. Mandar um autor procurar defeitos por causa de um `3`
é o defeito que este código existe para impedir — nove crashes já foram renderizados idênticos a nove
achados, e o autor foi caçar coisas que não existiam.

```bash
rc=0
abcli check . || rc=$?          # ⚠️ `|| rc=$?`, NUNCA `abcli check .; rc=$?`
case $rc in
  0) ;;
  1) echo "::error::ADR violations"; exit 1 ;;
  3) echo "::error::o portao NAO CONSEGUIU VERIFICAR — isto nao acusa ninguem"; exit 1 ;;
  *) echo "::error::abcli check saiu $rc"; exit 1 ;;
esac
```

⚠️ **O `|| rc=$?` não é estilo — é o que faz o `case` existir.** Esta página ensinou
`abcli check .; rc=$?` durante meses, e no GitHub Actions o shell por omissão é `bash -e {0}`: o script
**morre no primeiro código não-zero**, antes da linha do `rc`. O @nexo mediu-o no `adr-compliance.yml` da
plataforma — zero ocorrências das três mensagens no log real, com controlo. O `case` estava lá, correcto,
e nunca foi impresso. E o passo que o `abcli plan` emitia era pior: `./abcli check .` a seco, portanto
**nenhum chamador, em repo nenhum, alguma vez distinguiu o 1 do 3** (corrigido no plano v7).

Falha nos dois casos — deve falhar — mas quem lê o log fica a saber qual dos dois aconteceu. **Sem
isso, todo o trabalho de separar os estados morre na tua última linha.**

E as duas contagens saem **separadas**, nunca somadas: `1 of 9 violated` ao lado de `8 não chegaram a
ser avaliadas`. «Não consegui verificar» e «falhaste a verificação» mandam-te a sítios diferentes, e
só um deles tem alguma coisa para encontrar.


```bash
abcli check                    # the ADR quality-gate on this repo
abcli check --staged           # only what git has staged  (what the hook runs)
abcli check --format json      # for agents and CI
abcli explain adr-031          # what this rule wants, why it exists, how to argue with it
abcli install-hooks            # a pre-commit hook that calls the INSTALLED cli, not a copy of it
```

`abcli check` is the same gate in your editor, your pre-commit hook, and CI — because it *is* the same gate
in all three. It exits non-zero on a violation.

**`abcli explain` prints the rule's INTENT, never its detector.** That is deliberate and it is not
gatekeeping: a `require:` clause is only a *proxy* for the intent, and a developer who can read the proxy can
satisfy the proxy **without** the intent — `adr-031` matches an import line, so publishing the detector makes
a dead import the way past. **You publish the dish, not the recipe.** The waiver comment stays public,
though: a declared exception lands in a diff where a reviewer sees it, and an evasion never does.

### G3 — `abcli check --app-pages <frontend>`

```bash
abcli check --app-pages apps/web                      # each data door on the app's own pages: WARNING or REFUSED
abcli check --app-pages apps/web --today 2026-12-20   # judged as that day (default: today)
abcli check --app-pages apps/web --cutoffs '{"list": "2026-12-15"}'   # a REHEARSAL: a kind's day over the module's
abcli check --app-pages apps/web --list-pages         # first, one `PAGE [kind] — <page>` line per page read
```

G3 is the working-copy rule on an app's own pages: a page reads and writes business data only through a copy, never
through the app's own client. It is the **platform's own module** (`omnicast/read/app_pages.py`), carried verbatim, so
an app's CI runs it without OmniCast. Its lines and exits are the module's, **not the ADR gate's**:

- `0`: no door, or only warnings;
- `1`: at least one door REFUSED, because its kind's cut-off day has come;
- `2`: the folder has no `src/`, a malformed `--today` or `--cutoffs`, or a usage error.

Every run ends with `read N pages`, so a clean page leaves a trace too. `--list-pages` names each page read before
the warnings (platform #2984). G3 also refuses a copy a page makes by hand, `new OmniWorkingCopy(` or an object shaped
like one, since only `@omnianvil/working-copy` makes a copy (platform #2988). The copy carried is platform 35f0f4ce9's (#3454): its advice names what is poured today, a dashboard's or list's poured copy
module when it exists, and for an override, that it draws the answer it is handed.

There is no `--format json` with `--app-pages`: the module's verdict is text (its one JSON output, the `--census` inventory, is not an abcli flag), and abcli does not invent one. Read the exit
code and the lines. Asking for it is a usage error that says so (exit `2`).

A kind's cut-off day is set when the Principal approves that kind's template (30 days after it). The day lives in the
platform's module, and it reaches your CI with the abcli cut that carries it. Until then that kind's doors stay
warnings. **`--cutoffs` is for a test or a rehearsal, never for an app's CI**, since an app that passed its own days
would be setting its own deadline. Whenever it is given, abcli says so on stderr.

The days this abcli carries (platform 35f0f4ce9, unchanged since #2970; the Principal's date on cerebelo-R38): **record pages from
2026-12-15**. Dashboards and lists have no day yet. Before its day, a door's warning already names it (`WARNING [record,
refused from 2026-12-15]`).

### O veredicto diz que abcli o produziu

Antes do veredicto, o `check` (e o `--staged`) diz a versão do binário que correu e o pin do `.abcli.lock`, e
**avisa quando diferem**: um `.abcli/bin/abcli` velho ao lado de um pin novo dá o veredicto de outra versão.
O CI corre sempre o pin, verificado por sha256; à mão, corre o binário pinado (`abcli pin fetch`). O `--format
json` leva `abcli_version` e `pinned_version`.

### `--format json` — o veredicto inteiro, para agentes e CI

```json
{"exit_code": 3, "rules_total": 10, "violated": [], "violations": [],
 "unevaluated": [{"rule": "adr-058-fixtures-tenant", "why": "nao encontrou ficheiro NENHUM…"}],
 "no_subject": ["adr-058-fixtures-tenant"],
 "declared_inapplicable": [{"rule": "…", "reason": "…", "owner": "…"}],
 "false_declarations": []}
```

A chave `violations` é a **mesma** do `--staged` (uma forma, não duas). As `unevaluated` são o que o
veredicto de texto diz em palavras: o que **não** foi certificado.

⚠️ **A flag existia e devolvia texto** no caminho do repo inteiro — o `fmt` só *silenciava*, e silenciava
justamente o terceiro veredicto. No `--staged` sempre emitiu JSON a sério, com um teste a guardá-lo: havia
teste da flag, na porta que ninguém usava. Medido pelo @maratona no `omnianvil/provider`, que queria
comparar as regras não avaliadas com uma lista declarada e ficou sem base.

### `.abcli-adr.waivers` — declarar que uma regra NÃO SE APLICA a este repo

Uma regra sem sujeito num repo onde as outras vêem ficheiros dá `3` — e **com razão**: «zero violações
sobre zero ficheiros» e «zero violações sobre 68» saem com as mesmas palavras, e a diferença é tudo. Mas um
repo que legitimamente não tem aquele assunto ficava condenado ao `3` para sempre, sem saída. O
`omnianvil/provider` **nunca teve um CI verde desde que nasceu** por causa disto: é um serviço único, não um
monorepo, e duas das dez regras não têm sujeito lá por desenho.

```jsonc
// .abcli-adr.waivers      no TEU repo — cai num diff, onde um revisor a lê
{
  "adr-031-analytical-repository": {
    "reason": "este repo e' um servico unico; nao ha repositorio analitico",
    "owner": "papi"
  }
}
```

- **Sem `reason` ou sem `owner`, a entrada não se aplica — e o portão nomeia-a.** É o `# noqa` que recusamos: sem
  dono não há revisão. O ficheiro aceita comentários (JSONC); um ficheiro ilegível é dito, e conta como «não
  avaliado» (`3`), nunca como vazio em silêncio.
- **`regra::<glob>` dispensa um GLOB sem ficheiros, nunca um ficheiro.** Para dispensar uma violação NUM
  ficheiro, o marcador vai nesse ficheiro, com a razão (`abcli explain <regra>` diz qual).
- **Aparece em TODAS as corridas**, nunca atrás de uma flag — uma dispensa que ninguém vê é a deriva que ela
  foi declarada para impedir.
- ⚠️ **E é FALSIFICÁVEL**: no dia em que um ficheiro casar o glob da regra dispensada, o portão fica
  **vermelho** e diz quantos, nomeando quem declarou. Uma dispensa que nunca pode ficar vermelha não é uma
  decisão — é cegueira com papelada.
- **Não aponta o glob para o vazio.** Isso devolveria `0` sobre conjunto vazio: verde a mentir, que é pior
  que o vermelho honesto. O glob fica onde está; o que muda é alguém **decidir**, com nome.

Vive no teu repo e não na regra de propósito: o `explain` guarda o detector como privado (publicar como a
regra decide ensina a evadi-la), e a dispensa é o contrário — pública e declarada.

#### Dispensa por GLOB — `"regra::glob"`

Uma regra pode ter dois globos, um a alcançar o teu código e outro a nomear um arranjo que o teu repo não
tem. Declarar a **regra** inaplicável aí seria desligar uma regra que **se aplica**:

```jsonc
{ "adr-037-uuid-v7::external-apps/*/backend/**/models.py": {
    "reason": "este repo nao e' um repo de apps externas", "owner": "papi" } }
```

As duas chaves dizem coisas diferentes, e por isso são chaves diferentes:

| chave | afirmação |
|---|---|
| `regra` | «esta regra não tem assunto neste repo» |
| `regra::glob` | «este CAMINHO não existe neste repo» — a regra continua armada pelos outros globos |

⚠️ **O detector do glob morto não sai, e é deliberado.** Ele existe por uma medição: duas regras varriam um
caminho que não existia, alimentadas pelo glob irmão, e quando o caminho foi corrigido apareceram **88
violações reais em 18 ficheiros**. O que faltava ao sinal era distinguir «o caminho mudou debaixo da regra»
(defeito) de «este repo não tem esse caminho» (facto) — um sinal que responde igual em dois estados
diferentes está a falar do instrumento, não do mundo.

As duas dispensas são falsificáveis: a de glob fica **vermelha** no dia em que o caminho declarado como
ausente passar a casar ficheiros. E uma dispensa que nomeia um glob que a regra **não tem** também é
vermelha — ou a regra mudou os globos dela, ou o sidecar tem um engano; uma dispensa que não corresponde a
nada não dispensa nada, e dá a impressão de que alguém decidiu. (Caso do @papi, `omnianvil/provider`.)

> **If a gate misfires on your code, that is not something to work around quietly.** It is a `question`
> issue, and it is the fastest way to get the rule fixed. See [feedback](#the-feedback-channel).

---

### ADR-012 — the structure of a job task (`adr-012-task-structure`)

`abcli check` also reads every function decorated with the worker SDK's `task` (`from omnianvil.core.jobs import
task`, or `<alias>.task` of `omnianvil.core.jobs` imported `as` something), in production code — not under
`tests/`, not `test_*.py`, not `conftest.py`. It is the same population as the platform's CI check, so the two
never disagree on what is a task. It reads the task's own body, by AST, and six rules apply:

```
T1  database writes only through T (async with ctx.transaction() as T) — no second connection or session
T2  no commit(), rollback() or close() in the task
T3  ctx.after_commit(fn) before the transaction opens, never inside it or after it
T4  no HTTP client unless the decorator declares external_effects="…"
T5  no clock value unless it declares clock_columns=; random is always flagged (a new uuid7/uuid4 id is fine)
T6  the task type's name — the decorator's first argument — is a string literal
```

A finding names the rule, the file, the line and the call it saw. A reasoned waiver on the flagged line exempts
that rule there — `# abcli: waive T4 — the client retries with ctx.idempotency_key` — and a waiver without a
reason is itself a finding. A waiver never exempts the task from `assert_idempotent`. With no task in the tree,
the check says `0 task types in production code — nothing judged`, which is not a pass.

### The platform's permission rules, vendored as data (`permission-keys`, `manifest-permission-prefix`)

Two rules `abcli check` runs over an app's `frontend/public/manifest.json` and `backend/declaration.json`, read
from the platform's `contracts/rules/` (copied, under a gate that turns red when the platform changes them —
never retyped here):

```
permission-keys             no `tenant.` key with `*` in its SECOND segment: one held pattern would reach
                            every app on the tenant
manifest-permission-prefix  every gate in menu[].permissions[], requiredRoles[] and roleDefinitions[].key is
                            a tier role tenant.<app>.<tier>, or starts with the declaration's
                            keycloak.profile_prefix and '.' — exactly, case-sensitive (oracle_hcm. is not
                            oracle-hcm.); with no prefix declared, every non-tier gate fails
```

`new app` writes both files in the shape both rules accept. On the platform tree neither judges: the first has
the platform's own lint, and the second is about one app.

## `abcli ci` — run YOUR CI, here, before you push

```bash
abcli ci                            # every job in .github/workflows/ci.yml
abcli ci --job test                 # just one
abcli ci --workflow .github/workflows/other.yml
```

**This is the bench.** It executes each job's `run:` steps from your actual workflow file — not an
approximation of them, not a second implementation that can drift. It skips the `uses:` setup steps (the repo
and the toolchain are already here) and covers the plain `test` job that `check` and `federation-check` do
not. It also feeds each step the environment the runner would: the workflow-level and job-level `env:` blocks
(a step-level `env:` wins), and the runner state files — `$GITHUB_OUTPUT`, `$GITHUB_ENV`,
`$GITHUB_STEP_SUMMARY`, `$GITHUB_PATH` — so a value a step writes to `$GITHUB_ENV`/`$GITHUB_PATH` reaches the
next step, exactly as on GitHub. A workflow abcli itself renders runs green on the bench.

And it does the one thing that makes a local green *worth something*:

> ### A rich dev box lies.
> Your ambient venv and `$PYTHONPATH` leak onto `sys.path`, so `pytest` passes on your machine and the clean
> runner fails on a dependency it never had. **`abcli ci` runs the steps with that leak STRIPPED.** A green
> here is a green there.

That is the difference between a bench and a wish. Iterate here at three seconds a loop instead of pushing to
find out at six minutes a loop — and never in billed CI minutes.

---

## Wiring a repo to the engine

```bash
abcli engine init                   # plant .npmrc, scripts/fetch-sdk.sh, .github/workflows/ci.yml
abcli engine init --force           # overwrite them (review the diff before you commit)
abcli engine sync                   # refresh the vendored engine wheel in sdk/
abcli federation-check              # is this app ready to federate into the portal AND stand alone?
```

`engine init` is safe to re-run: existing files are **skipped** unless you pass `--force`. With `--force` it
**overwrites** your `ci.yml` and `fetch-sdk.sh` — if your CI is customized, read the diff.

**`federation-check` is strict, and it fails early on purpose.** It exits 1 on the four gaps that only ever
surface later as a blank menu in the portal: an `@omnianvil/*: workspace:*` dependency, a relative `tsconfig`
`extends`, a misplaced `.npmrc`, or an absolute `http://localhost` API baseURL. Wire it into CI beside
`check`.

---

## Scaffolding

```bash
abcli new app                       # a new MFE application from an AppSpec
abcli new entity                    # a DDD N0/N1 entity inside an existing backend
abcli new app-registration          # registration seed files for an app
abcli design-app                    # free text → an app + backend spec
abcli scaffold-app                  # scaffold from an AppSpec JSON
abcli gen-api                       # typed openapi-fetch client wiring for an MFE
abcli gen-api --populate            # schema.gen.ts from the backend's OpenAPI, every format: uuid as a branded UUID
abcli bip build|check --root bip    # BI Publisher pairs from declared reports (OmniCast's BIP addon, offline)
abcli docs scaffold                 # docs/<persona>/<type>/ — tutorials, how-tos, reference, explanation
```

---

## Running it

```bash
abcli dev                           # this app's backend inside the closed devbox image
abcli dev --stack                   # …and its whole depends_on closure, behind the portal
abcli dev --app-only                # …and I know it has dependencies that will not be up
abcli doctor                        # preflight: docker, toolchain, image, ports, app config, and your STACK
```

`abcli dev` runs against the **compiled** platform and the public SDK — you build and run your app; you never
receive our source.

### If your app declares `depends_on`, read this

`abcli dev` boots **one** container. An app that declares

```json
{ "id": "people-hub", "depends_on": ["oracle-hcm-connector"] }
```

is not "the app minus a feature" when its dependency is absent — it is an app whose upstream calls fail
**invisibly**: the directory comes back **empty** and the guarded routes **401**, which reads exactly like
success. That is the worst failure a devbox can have, so `dev` now says it out loud before booting, and
`abcli doctor` prints your whole stack — every app in the `depends_on` closure, in boot order, with the port
and edge route each will answer on, and a ✗ against any dependency no checkout provides.

Dependencies are located by their **declared `id`** (never the folder name) in sibling checkouts — your
multiroot workspace. Add more places to look with `--app-root <dir>` or `$ABCLI_APP_ROOTS`.

Once you have accepted the gap, `abcli dev --app-only` silences the banner. **Treat an empty index in that
mode as unproven, not as data.**

### `abcli dev --stack` — your app AND its dependencies, behind the portal

```bash
abcli dev --stack        # generate the whole closure as a compose overlay + edge routes
```

It writes three files under `.abcli-devstack/`:

| file | what it is |
|---|---|
| `apps.compose.yml` | one unit per app in the closure — a backend (your repo's uvicorn inside the devbox image) and a static MFE host |
| `apps.nginx.conf` | the edge routes: `/api/<id>` and `^~ /apps/<id>/` per app |
| `apps.db-init.sql` | `CREATE DATABASE` per app — each app owns its migrations, none owns its own database |

**The platform base is not generated, and that is deliberate.** The base (postgres, keycloak, the compiled
services, and the portal on `:8000`) is the platform's own `docker-compose.devbox.yml`, and it **travels
inside the published devbox image**. `dev --stack` prints the `docker cp` that extracts it. abcli does not
carry a copy, because a copy is a second source of truth that drifts from the first — silently, which is the
one failure mode this whole toolchain is built to refuse.

The MFE is served at **`/apps/<id>/`** — the app-id canon (#39), derived from your `id`, never read from a
registry. A live registry was once observed serving `/apps/<id>-service/`; that registry was the violation,
and reading the path from it would have baked one service's bug into every app this generator ever writes.

**Your devbox image must be recent.** The stack's edge needs three *global* nginx directives that live in
the base conf shipped inside the image (the fat-JWT header buffer, the exact-match OIDC callback, and the
same-origin flag). They landed on 2026-07-17; an older image does not carry them, and the generated routes
being perfect will not save you. It is the same frontier as the app-id canon — a pre-fix image also carries
the registry that serves `/apps/<id>-service/` — so one pull closes the whole bundle.

Recognise it by the symptom, because none of these say "old image":

| you see | it is |
|---|---|
| the portal loads but lists **0 apps** | the MFE path canon — old registry |
| every `/api` call with a Bearer returns **400** | the header buffer — the persona JWT is ~10KB |
| login redirects to **"Page not found"** | the OIDC callback proxying to Keycloak instead of the SPA |
| the SPA calls `localhost:<port>` your browser cannot reach | the same-origin flag missing |

All four: `docker pull` the devbox image and re-run.

> **Honest status:** the artifacts mirror a stack that was proven by hand on a real docker host — every
> nginx line in them was falsified there, and each one silently breaks the portal when dropped. abcli has
> **not** booted them itself. Treat your first run as the falsification, not as a formality, and file what
> you find.

---

## `abcli devload` — package your app locally and hand it to a named cluster

```bash
abcli devload --cluster <slug>                     # THE act: package locally AND deliver
abcli devload --pack-only --out ./pkg              # produce the package, and ./pkg.tar.gz, and do NOT deliver
abcli devload --cluster <slug> --for '#6542'       # the act, done FOR a task: checked first, read back after
abcli devload --cluster <slug> --sha <40-hex>      # from an export (git archive): the commit it came from
```

**From an export, say its commit.** The release is named by the sha of the app's clean work tree. An app root
without git (a `git archive` export) has none, and its release was named `…-semsha-…` (abcli-dev#544). `--sha`
gives the commit the export came from, in full (`git rev-parse <rev>` where it was made). It is refused on a git
work tree, whose sha is git's to say.

⚠️ **One act, one verb.** Packaging and delivering are not two steps you chain — they are the two
halves of the same thing, which is why there is a `--cluster` and not a `pack` followed by a `push`.
There is **no default**: you either name the cluster or you say you are not delivering. A default that
did not deliver would be the flag that one day skips the delivery with nobody noticing.

⚠️ **`--out` names the package's directory, not a folder to put it in.** A pack replaces that directory whole, so
it takes only a new or empty directory, or one an earlier pack made (the package carries a `.abcli-devload-package`
mark, which never travels in the tarball). A directory holding anything else is refused before a byte is removed
(abcli-dev#549: through 0.5.131, `--out` emptied whatever directory it was given).

**`--pack-only` writes the tarball a delivery sends** beside the package's directory (`--out ./pkg` gives
`./pkg.tar.gz`, `omni.config.json` at its root), and says where. Until it did, the receipt named only the directory,
and owners made their own tar (abcli-dev#548). An existing file there is replaced only when it is an earlier package's
tarball. `--for` is refused with `--pack-only`: a task is checked against a delivery, and that tarball is yours
to send.

**`--for` names the task the act is done for** (`devload`, `platform-update`, `seed demo`): `#6542`, quoted, because
the shell reads `#` as a comment. The task must be your claim and not finished: an open task (claim it first), a
finished one, another seat's claim and a task of another square (`platform:#6542` from abconvoy) are each refused by
name, and nothing is sent. abcli reads the task through `convoy work task show` when the host has convoy, and through
its own copy when it has none or convoy refuses for its address. A store code, `malho-R50`, is still accepted while
the requests retire: a request must be approved, an action or item your own and open.

**Every package says where it came from, in `source.json` at its root** (plan #654, task #3379):
`{"schema": 1, "app", "version", "repository", "commit", "abcli", "lock_sha256"}`, and no time.
- `repository` is `GITHUB_REPOSITORY` in Actions, else the `origin` remote's owner/repo, else `null`. A local path for
  `origin` names no repository.
- `commit` is `null`, with `"dirty": true`, when a file the package carries differs from `HEAD`. That includes the
  descriptor, a new file under the backend and a page under `docs/`; the built front does not count. A release
  refuses such a package.
- The tarball is reproducible: two packs of one clean commit give one sha256, with each file at the commit's time and
  no owner. The receipt prints the commit, or why there is none.

**The package carries the app's `docs/`, checked before anything is packed** (plan #709). The docs portal reads it
from the installed package. That copy is the installed version exactly, works on a sealed cluster and needs no read
credential.
- `docs/` travels at `docs/`, as the backend does: the files git knows, tracked and new, never an ignored draft or a
  built site.
- The check is the rule of `abcli docs validate`. An error refuses the pack before a byte is written, naming each
  failure: a missing `_meta.json`, no `plane`, an unknown persona. A warning, such as a declared persona with no page
  yet, is printed and refuses nothing, because `docs gen` may fill it.
- An app with no `docs/` packs as before, and the receipt says the portal will have nothing of it. `abcli docs
  coverage` is the gate that requires docs.

**`--cluster` never reports "delivered" on the route's word alone.** The route answers `200` only
when the app is serving — and then `devload` asks for the app's `remoteEntry` **through the edge**,
the way a browser will. Two instruments, looking at the same door from different sides:


**This is not `publish`, and that is deliberate.** They are two *stations*:

| | who decides | front goes to | the app |
|---|---|---|---|
| **production** | the operator, from cluster-admin | bucket / CDN | stays |
| **development** | the programmer, with `devload` | the web container (no CDN) | is replaced at will |

If they shared a verb, someone would eventually build one path that serves both — and it would serve
both badly. **The verb carries the station in its name**: nobody runs `devload` thinking they are
installing to production. The flag people forget is inside the word. (ADR-116, which deliberately
reopens ADR-104 and says which of its two reasons fell and which did not.)

### What travels: exactly what your app declares

Your app declares its delivery in `omni.config.json`, relative to the app's root:

```json
"delivery": {
  "frontend": "frontend/dist",
  "backend": "backend",
  "requirements": "backend/requirements.txt"
}
```

`devload` copies each declared path into the package **at the same relative path**, and writes the
block into the package's `omni.config.json` **verbatim**. That is how the cluster reads it: the route,
the app-runtime supervisor and the installer all resolve `delivery` against the package root. There is
one description of where things are, and it is yours.

`abcli new app` writes this block for an app with a backend, and a `backend/requirements.txt` beside it.
That file holds the backend's third-party dependencies from `pyproject.toml`, **without `omnianvil-core`**
(the app-runtime provides it) and as **ranges, not pins**: the supervisor installs it constrained by the
runtime's own set, so each package the runtime carries resolves to the runtime's version. Keep the two
lists in step when you add a dependency. A frontend-only app gets no block, because a delivery carries a
backend.

```
frontend      the BUILT bundle — your machine builds it, the cluster does not
backend       SOURCE (.py), never a wheel
requirements  YOUR requirements file, byte for byte — devload does not compile one
```

⚠️ **The backend travels as source because your machine's architecture must stay irrelevant.** A dev
on AMD has to be able to hand a package to an ARM cluster. A wheel with compiled extensions is
architecture-specific and would break that; transpiled TS is neutral, the backend would not be.

### The requirements are yours, and devload does not rewrite them

An earlier `devload` compiled its own lock from `pyproject.toml`. Measured against the sample-app
before the first real delivery, that lock carried `-e ../../../packages/py/omnianvil-core` — a
monorepo path that does not exist in the container — and a `fastapi` pin that was not the image's.
The app-runtime image already carries the compiled core and the third-party packages it was compiled
against: listing the core would shadow the one the platform runs, and a drifted pin replaces a
package the core depends on, which **changes behaviour without an error**. The file you declare is
the one that knows this; a lock derived beside it was a second source of truth, and it was winning.

The supervisor **skips `pip install` when the requirements' sha256 has not changed**. `devload` prints
that `lock sha256` — the hash of your declared file, as it travels — so you can compare it without
opening the package.

### What it refuses, on purpose

| | |
|---|---|
| no `delivery` declared (or no `backend`/`requirements` in it) | **refuses** — it will not invent a package layout or a lock for you; the refusal shows the block to add |
| a declared path that does not exist | **refuses**, naming the key |
| a declared path that is absolute or climbs out with `..` | **refuses** — the package is your app, not your disk |
| the declared frontend is not built | **refuses** — packaging an unbuilt front raises no error anywhere: the package ships, the delivery runs, and the app serves an empty directory. The symptom shows up in someone else's browser, far from the cause |
| the declared frontend exists but is empty | **refuses** — a half-finished build is not a build |
| no `omni.config.json` | **refuses** — an app is identified by its manifest |

A backend-only app declares no `delivery.frontend`, and that is legitimate: nothing is packed for the
front and the route returns no `remoteEntry` to check.

`__pycache__` never travels: it is bytecode from *your* machine, and carrying it is the same class of
error as the wheel, in miniature.

### What `--cluster` checks, in order — cheapest refusal first

```
configuration  →  password at rest  →  who answers  →  platform version  →  package  →  authenticate  →  (send)
```

Everything up to the version is **local or public**: a wrong cluster or a committable `.env` refuses
before a package is built and before a password leaves your machine. Packaging comes *before*
authenticating on purpose — a wasted package costs time here; a wasted authentication sends a
password over the network for nothing.

**Configuration** — per cluster, in the private `.abcli.env`. The slug is kebab, the key is snake:

```
ABCLI_CLUSTER_SEALED_CLUSTER_URL=https://sealed.itersuite.com    # the apex only
ABCLI_CLUSTER_SEALED_CLUSTER_USER=external-apps/sample-app       # your publisher id, slash included
ABCLI_CLUSTER_SEALED_CLUSTER_PASSWORD=…
```

**Or one value: a service account.** Instead of `_USER` + `_PASSWORD`, an agent keeps its own account's
single value (`omni-sa1.…`, shown ONCE by the tenant-admin console) in the vault:

```bash
abcli secret set ABCLI_CLUSTER_SEALED_CLUSTER_TOKEN --stdin    # paste the whole value, end with Ctrl-D
```

`_URL` is still needed: the credential carries its own `tokenUrl`, and **its origin must be `_URL`'s**, or
nothing is sent (the secret goes only to the cluster you named). A `_TOKEN` beside `_USER`/`_PASSWORD` is
**refused**, with both named and where each came from; keep one. A `_TOKEN` line that is present and empty
is refused too; it never falls back to the password.

⚠️ If you write the dash (`ABCLI_CLUSTER_SEALED-CLUSTER_URL`), the shell would not export it — but
`.abcli.env` is loaded by `dotenv`, which **does**, under the wrong name. You would see the line and be
told the URL is missing. The refusal now names the near-miss and the right spelling. There is **no
default cluster**: a mistyped slug stops here instead of delivering somewhere else.

**Who answers** — `GET /api/platform/public/environment` (public, no credentials) returns the cluster's
own identity, and it must equal `--cluster`. If your URL points at another cluster, `devload` refuses
and names both. If the cluster does not say who it is, it **also refuses**: nothing downstream checks
this again.

**Platform version** — compared against your manifest's `requires.platform`. It never refuses (the
cluster's package index is the real gate at install time), but it never stays quiet either:

| | |
|---|---|
| matches | silent |
| differs | warns, continues — if install fails to resolve, start looking here |
| cluster declares none | warns that it **could not compare**, continues — normal where no installer provisioned |

**Core floor** — your backend's `pyproject.toml` (`[project].dependencies`, at `delivery.backend`) declares
`omnianvil-core>=X`; the public environment's `app_runtime.core` says which core the cluster's guests import. This is
the rule of the supervisor's `core` step, read **before** packing. When the cluster gives `app_runtime.core_stamp`
(platform#2016), the volume's own `CORE_VERSION`, the floor is compared with it: it is what a new release imports. So a
release below the volume's core never leaves
your machine. An unknown is never a refusal, and neither is the running guests' core: the supervisor still checks it at
delivery.

| | |
|---|---|
| meets the floor | says it: `core: omnianvil-core <v> cumpre o piso …` |
| below the floor, against the volume's own stamp (`core_stamp`, or `core_state` `stamp`) | **refuses before packing**, naming both versions |
| below the floor, against the running guests' core (`core_state` `reported`, and no `core_stamp`) | **warns, and delivers**: a guest reports the core it imported when it started, and a `platform-update` moves the volume under it, so a new release may import a newer one. The supervisor decides |
| the cluster does not name its core (`core_state` not `reported` or `stamp`, or an older platform) | a note (ⓘ), continues |
| your backend declares no floor | silent |

A low floor never refuses, and nothing keeps a floor current (@rubi). So `devload` also reads the core your
backend's `uv.lock` resolved, the one the app was built and tested against. When that core is **newer** than the
one the cluster's guests import, it prints a note (ⓘ) naming both, never a refusal. Only a built artifact's version
counts (a registry, the `sdk/` find-links, a URL, a wheel), never a tree's (`editable`, `directory`, `git`), and only
when the cluster names its core, as above.

**Authenticate** — Keycloak password grant against the `iter-devload` client. The three refusals that
can share an HTTP 401 are told apart by Keycloak's `error`, because they send you to different places:

| | means | do |
|---|---|---|
| `invalid_grant` | your user or password is wrong | fix `.abcli.env` |
| `invalid_client` / `unauthorized_client` | the cluster has **no `iter-devload` client** yet | nothing — **do not rotate your password**, it was never judged |
| HTTP 404 | the token path is wrong (the `/auth` prefix) | fix the URL |

A correct password blamed for a missing client is a developer rotating a credential that worked.

**With a service account** (`_TOKEN`), the grant is `client_credentials` at the credential's own `tokenUrl`,
the secret in the form body (never the URL, never argv), one access token per command (it lives 300 s and
there is no refresh). Its refusals are told apart the same way:

| | means | do |
|---|---|---|
| `invalid_client` | the secret is wrong, or the account was **rotated**, disabled, expired or deleted | ask for a new credential: a rotation stops the old value at once |
| `unauthorized_client` | that client may not use `client_credentials`, so it is not a service account | this is not a value the console issues for an agent |
| HTTP 404 | the `tokenUrl` inside the value does not exist | ask for a new value; it is not yours to edit |

The receipt says who acted: ``autenticado em `<cluster>` como `iter-svc-<name>` (conta de servico) ✓``. That
same name is what the platform records for the delivery. A `403` after authenticating is the route's own
sentence: the account lacks `cluster.app.devload`, or it is not an operator in the dev-gate allowlist.

**Requirements pins** — after authenticating and before sending, `devload` reads the constraints the cluster's
guests apply (`GET /api/cluster/app-runtime/constraints`, which asks for `cluster.app.devload`). The supervisor
installs your `requirements.txt` with `-c` over that set, so a requirement the runtime's version does not satisfy
is refused there as unsatisfiable, and nothing is installed. `devload` refuses the same case first. It is the only
case it refuses:

| | |
|---|---|
| every requirement the runtime carries is satisfied | says how many were compared, with the image tag |
| a requirement the runtime's version does not satisfy | **refuses before sending**, naming your requirement and the runtime's version |
| a package the runtime does not carry | not compared: uv is free to resolve it |
| a constraint with a marker, or a name on two lines | left out and counted: it has no one version from here |
| the route refuses (401, 403), is absent (404, an older platform), or no guest has reported (503) | a note (ⓘ), continues |
| the guests disagree (`mixed`), each one named; the text does not match its sha256; the digest is not the public environment's | a note (ⓘ), continues |

### What you are told after sending

| the route | the edge | `devload` says | exit |
|---|---|---|---|
| refuses | — | **the route's own sentence, verbatim** (a `403` "the dev-gate is off here" and a `403` "your publisher does not own that namespace" share a code and send you to different places) | 1 |
| `200` | reaches the `remoteEntry` | **delivered** | 0 |
| `200` | no front declared | **delivered** — backend-only app, nothing to verify from outside | 0 |
| `200` | does **not** reach it (or answers with an HTML page — a login in front) | the platform says it is serving and the edge does not reach it: **the problem is between the container and the edge, not your package** | 1 |
| `200` | cannot be asked | delivered inside, **not verified outside** | 3 |

Anything that is not the platform's refusal envelope (a proxy's `502`, a router's `404` page, an
uncaught crash) is said to be exactly that — **not** the route refusing. And a timeout does not mean
"not delivered": the route is synchronous, so it may have finished — check the edge before re-sending.

**Provenance.** `devload` sends the branch it was run from, and the commit **only when the app's tree is
clean** — a devload is uncommitted work by nature, and sending `HEAD` for a package that holds changes
`HEAD` does not have would be false provenance that looks exact.

### Credentials

The dev authenticates with a **Keycloak username and password** of the target cluster, kept in the
private `.abcli.env`. A user in cluster A's realm does not exist in cluster B's — the refusal is the
absence, so there is no shared-credential mode to get wrong. An agent uses its own **service account**
instead (`ABCLI_CLUSTER_<SLUG>_TOKEN`, above): one value, the account's roles decide what it may do, and
the platform records the act under its name.

⚠️ **abcli refuses to run when a credential key lives in a file git would commit.** Not because the
file sits inside a repository — it almost always does, and it also carries innocent config people
commit on purpose. The discriminator is whether **git** would carry it (`git check-ignore`), and
"cannot ask git" refuses too: for a password at rest, *don't-know* weighs like the danger, because
the "later" of a committed secret is the history of every clone.

---

## `abcli platform-update` — bring an `omni` cluster's sources to a ref, and build packages by name

```bash
abcli platform-update --cluster omni                          # sources to `main`, build what MOVED
abcli platform-update --cluster omni --ref 7fd908c            # pin a sha (see the first-clone note)
abcli platform-update --cluster omni --build ui,core-auth     # build exactly those two packages
abcli platform-update --cluster omni --build none             # fetch only, build nothing
abcli platform-update --cluster omni --accept-breaking app-a  # update even though it breaks app-a, by name
```

⚠️ **An update that would break an installed app is refused, and nothing is applied** (the compatibility gate,
platform#2125). The cluster compares each installed app's recorded `requires.features` with the catalogue the
update brings, before the front moves. The refusal names each app with its sentence, says how to proceed, and
names the flag: `--accept-breaking a,b` accepts those apps by NAME, never a blanket yes. On success the receipt
lists every app that is not compatible and counts the rest; `not checked` (the cluster could not compare) never
blocks.

⚠️ **This is not `devload`, and the credential is the difference.** `devload` delivers **one guest app**
with the app publisher's keys. This verb changes **what the whole cluster runs**, so the platform opened a
separate role for it (`cluster.platform.update`). It reads its own keys and never the publisher's pair:

| | keys | what it can do |
|---|---|---|
| `devload` | `ABCLI_CLUSTER_<SLUG>_USER` / `_PASSWORD` | deliver one app, bounded by the dev-gate allowlist |
| `platform-update` | `ABCLI_CLUSTER_<SLUG>_ADMIN_USER` / `_ADMIN_PASSWORD` | replace the cluster's platform sources |
| either, as a service account | `ABCLI_CLUSTER_<SLUG>_TOKEN` (one value) | what the ACCOUNT's roles allow: `cluster.app.devload`, `cluster.platform.update` |

Both read the same `ABCLI_CLUSTER_<SLUG>_URL`: one cluster has one address.

With a service account the separation moves from keys to **roles on the account**. A `_TOKEN` beside the
verb's own pair is refused (see `devload`); a `403` from this route names the account and the
`cluster.platform.update` role it lacks, which the tenant admin grants.

⚠️ **It never says «updated», because the route cannot promise it.** The platform composes its
`PYTHONPATH` from the source volume **at container boot**, and the process answering your request is the
one that would have to restart. `200` means *the sources are in the volume at this sha*. What is still
missing is printed every time, and the front half is immediate (vite reads from disk per request) while
the back half waits for a bounce.

**Three verdicts, and the middle one is why the verb exists:**

| exit | what it means |
|---|---|
| `0` | the sources are at the ref and every requested build finished |
| `3` | **I do not know** — the wait ran out and the build is still running inside the `web` container |
| `1` | refused, or a build failed, or there is no builder to run it |

**The core the volume now carries** is on the receipt (`core: <version>`), from the volume's own
`scripts/release/core-version.sh`. `core: unknown — <why>` is the cluster saying it could not name it (no
`omnianvil-core-v*` tag reachable, or a ref older than the script); `core: not said` is an answer without the field.

⚠️ **Running out of `--build-timeout` is not a failure.** Printing "failed" there would have operators
re-launching a compilation that is already going. The verb says where to read the real outcome instead.

⚠️ **A sha works on an update and fails on a FIRST clone.** An empty volume is cloned with
`--branch <ref>`, which only takes a branch name; once the volume exists, a sha is fetched and checked
out. Ask for a branch first, then pin the sha with a second call — the verb translates git's message,
which otherwise names a *branch* you never mentioned.

⚠️ **With no `--build`, the verb builds the packages this pull moved** — that is the client's default,
and it is not the route's. The route keeps `[]`, because its other caller is step 3 of the installer, and
`[]` meaning *changed* there would make every install pay for the whole package set. The word that asks
for nothing is `--build none`, and the receipt says which of the two you are getting **before** the build
runs.

The reason the default builds: sources at a new sha while the front still serves the **old packages from
the image** is the state that reads as «done» and is not — and when *this* pull moved packages that are
still served from the image, the cluster's own warning is the last line you see. That is the state that
takes the portal white. The list of what is still served from the image is printed either way.

---

## `abcli secret` — this tool's own vault, one per tool, nothing shared

abcli keeps configuration and secrets in **two files, with one job each** (ABCLI-ADR-015):

| | config | secrets |
|---|---|---|
| file | `.abcli.env` at the repo root | an **encrypted** vault, one per user |
| may be committed | yes | never |
| found by | the repo you are in | a **rule**, never a fixed path |

**The vault is this tool's and no other's.** abcli reads no other tool's vault, and no other tool reads abcli's.
If two tools need the same access, each gets **its own credential** — not two copies of one.

**Where it is, first rule that answers wins:** `$ABCLI_SECRETS_FILE` → `$XDG_CONFIG_HOME/abcli/secrets.enc` →
`~/.config/abcli/secrets.enc`. A variable that is set but blank is **said**, not silently skipped.

```bash
abcli secret status     # where the vault is, by WHICH rule, and whether this binary can seal one
```

```
  vault   /home/you/.config/abcli/secrets.enc
          absent — nothing stored yet · chosen by: default (~/.config)
  key     a passphrase, asked on this terminal
  crypto  ✓ ChaCha20-Poly1305 + scrypt — sealed and opened, and REFUSED a wrong key and a tampered blob
```

Exit `0` when the crypto is present **and refused** a wrong key and a tampered blob — a round-trip alone proves
nothing, since a do-nothing cipher agrees with itself. Exit `1` means **this binary** cannot seal a vault: a build
defect, never your configuration.

**What encryption buys, in exactly these words:** protection against *accidents* — git, logs, backups, pasted
output, a screen shared in a call. Not against someone with access to the same machine as you.

```bash
abcli secret set ABCLI_CLUSTER_OMNI_PASSWORD           # asked on the terminal, hidden, twice for a new name
printf %s "$VALUE" | abcli secret set NAME --stdin     # headless: the VALUE from stdin
abcli secret get NAME                                  # a fingerprint: sha256:1a2b3c4d · 24 chars
abcli secret get NAME --reveal                         # the value itself, for a pipe
abcli secret list                                      # the names, never a value
abcli secret rm NAME
abcli secret rekey                                     # a new passphrase; the values are untouched
abcli secret import old.env                            # moves the secret-shaped keys in; never deletes old.env
```

**The trailing newline, for `--stdin` and for `NAME_FILE`:** a single-line value's newline is transport (the
`echo`) and is cut; a multi-line value's is content (a PEM key ends in one) and is **kept byte for byte**. The
receipt says which happened — never silently.

**The value never goes on the command line.** `abcli secret set NAME=value` is refused, and the refusal tells you
to treat the value as exposed and rotate it — it is already in your shell history and was visible in `ps`. The
refusal never repeats the value.

**The key.** A passphrase, stretched with scrypt. It comes from `ABCLI_SECRETS_KEY` when that is set (agents, CI —
injected by whatever runs you, never written to a file), otherwise it is asked on the terminal. With neither, abcli
refuses and names what it found. A new vault asks for the passphrase twice. **Lose the passphrase and you lose the
vault** — there is no recovery, by design. `rekey` changes it; the old one stops working at once, so update
`ABCLI_SECRETS_KEY` wherever it is injected.

**A passphrase is one line.** Creating a vault or rekeying with one that contains a newline is refused, and
when a vault does not open with an `ABCLI_SECRETS_KEY` that ENDS in a newline, the refusal says so — before its
"or the file was altered", which the cipher has to say and which is the expensive thing to believe.

**What goes in.** Names ending in `_PASSWORD`, `_USER`, `_TOKEN`, `_SECRET`, `_KEY` or `_CREDENTIAL` — the same list the at-rest
guard uses. A cluster's `_USER` travels with its `_PASSWORD`: half a credential in a committed file is half the way.
Anything else is configuration and is refused here: it belongs in `.abcli.env`, where people can read it.

**Moving to two files — this version WARNS, a later one refuses.** On every command, on stderr, never changing
the exit code and never printing a value, abcli names three things the standard ends:

| found | what to do |
|---|---|
| a secret in `.abcli.env` (a name ending in `_PASSWORD`, `_USER`, `_TOKEN`, `_SECRET`, `_KEY`, `_CREDENTIAL`, with a value) | `abcli secret import .abcli.env`, then delete those lines |
| `publish` taking a key from the app's `.env` | move the line to `.abcli.env` — the `.env` is the app's |
| a `.abcli.env` beside the installed abcli | move its keys to your repo's `.abcli.env`, then delete it |

**How the verbs use it.** A verb that needs a secret the environment does not have opens the vault **at that
moment, and only then**:

| who is running | what happens |
|---|---|
| a person at a terminal | asked once for the passphrase — with a line saying which verb needs which name. Once per process. |
| an agent or a CI with `ABCLI_SECRETS_KEY` | opened without asking. |
| neither | the verb refuses and names what it found: the vault may hold it, and there is no key here. |

`abcli check`, the pre-commit hook and any verb that needs no secret **never ask**. The radio footer never asks
either — it rides someone else's command — and stays silent when the vault is locked.

**Only the names a verb asked for enter its environment.** The rest stays in the vault, so a process that verb
starts — a compose, a runner, a coding-agent CLI — does not inherit secrets it never needed.

**Who wins:** a variable already in your environment, then `NAME_FILE=/path` (below), then the vault, then
`.abcli.env`. A secret found in the config file loses to the same name in the vault.

**When a cluster refuses the credentials, the refusal says where each one came from** — the environment,
`.abcli.env`, a `NAME_FILE` (with its path) or the vault — so you fix the place it actually came from.

**A secret someone handed you in its own file stays there.** Put the PATH in `.abcli.env` — a path is
configuration — and abcli reads the secret from the file when a verb needs it, never copying it anywhere:

```bash
# .abcli.env
ABCLI_CLUSTER_OMNI_ADMIN_PASSWORD_FILE=/workspaces/.segredos/me/omni.cluster-admin.pass
```

The newline rule is the same as `--stdin`'s (below). A pointer that leads nowhere — a missing, unreadable or empty file — is
**said**, not quietly replaced by the vault's copy: somebody wrote it meaning that file.

| verb | what it asks the vault for |
|---|---|
| `devload --cluster X` | `ABCLI_CLUSTER_X_TOKEN`, or `ABCLI_CLUSTER_X_USER` + `ABCLI_CLUSTER_X_PASSWORD` — never for `--pack-only`, which sends nothing |
| `platform-update --cluster X` | `ABCLI_CLUSTER_X_TOKEN`, or `ABCLI_CLUSTER_X_ADMIN_USER` + `ABCLI_CLUSTER_X_ADMIN_PASSWORD` |
| `px *` | `PX_CREDENTIAL` first, else `PX_KEY` (or `INTERNAL_SERVICE_KEY`); and `CF_ACCESS_CLIENT_SECRET` if the vault is open anyway |
| `backlog *` | `COORD_API_TOKEN`, and `CF_ACCESS_CLIENT_SECRET` likewise |
| inference (`docs gen`, `new`, …) | the provider's key — and a locked vault falls back to the local CLI, never a crash |

⚠️ **A leftover px Stop hook does not know the vault.** The hook was retired on 2026-09-19 (the watch is a
per-session monitor now), but a box where it was installed before still fires it, and it reads `PX_KEY` from the
environment on its own. Remove it with `abcli px hook uninstall --user`.

---

## `abcli publish` — put your app on the shared dev environment

```bash
abcli publish                       # both halves: API + MFE
abcli publish --back                # the API only:  git push --force-with-lease HEAD:<branch>
abcli publish --front               # the MFE only:  build from HEAD, push the packaged dist
abcli publish --dry-run             # resolve + report what would go where; write nothing
abcli publish --status [<sha>]      # the receipt: did it land? (default: your last publish)
```

**Publish publishes your last COMMIT, not your working tree.** Both halves share that semantic: `--back`
pushes HEAD, and `--front` builds inside a clean export of HEAD — so the sha it stamps is provably what
shipped. Uncommitted changes never ship; when you have any, publish says so by name
(`⚠ N uncommitted change(s) did NOT ship (...) — commit to include them`).

One command puts your work on the shared dev environment — **front and back** — behind a single door. The
destination is resolved from your repo's own config; you never name a bucket, a storage credential, or a
git remote on the command line:

| source | value |
|---|---|
| `omni.config.json` | the app **id** → names `/apps/<id>` and `/api/<id>` |
| `DEVGATE_REMOTE` (`.env`) | git remote for the dev-gate refs — required |
| `DEVGATE_BRANCH` (`.env`) | default `dev-gate` |
| `DEVGATE_DIST_REF` (`.env`) | optional; default `<branch>-dist` |

**`--back`** force-pushes (with lease) your HEAD to the dev-gate branch; the host converges it — pull,
`uv sync --frozen`, reload. **`--front`** builds the MFE with your own toolchain (`scripts/vendor-types.sh`
then `pnpm build`) and pushes the packaged `frontend/dist` to a one-commit-deep dist ref; the host unpacks
and serves it. Force-updates are expected on both — these refs are live pointers, not history.

**The only credential is your GitHub identity.** Both halves are a `git push`, so being able to publish
*is* being a member of the org — nothing else to issue, carry, or leak. abcli never touches the storage
behind the environment, and a CI test on our side keeps it that way.

`--env` accepts only `dev-gate` for now — it refuses anything else by name. Higher environments promote
through CI, not through this verb.

### The receipt — `--status`

A publish is **asynchronous**: the push returns immediately, and the environment converges after it. The
publish id printed at the end **is the commit sha** you published — query its receipt any time:

```bash
abcli publish --status              # your last publish (remembered per-repo, in .git/)
abcli publish --status <sha>        # any publish id
```

The environment posts its verdict as **commit statuses** on that sha — also visible on the commit in the
GitHub UI:

| context | green means |
|---|---|
| `devgate/back` | pulled, installed, reloaded — **and the app answers its health probe** |
| `devgate/front` | the packaged dist was unpacked and served |

Exit codes are script-friendly: `0` every posted verdict succeeded · `1` any failure · `2` still pending
(no verdict yet is *pending*, never success). Reading the receipt uses the same GitHub identity that
pushed — no extra token, no extra surface.

#### An EMPTY receipt is the one thing `--status` cannot resolve for you

If the receipt carries **no verdict at all**, two states look byte-identical on the wire:

- **not yet** — the environment converges on a cycle and has not reached your sha;
- **never** — your app is not one of the environment's discovery *candidates*, so no cycle will ever post
  a verdict on it.

`--status` says so plainly, and tells you **how long** it has been empty — the one datum abcli owns. What it
will **not** do is guess: only the host knows its candidate list, and rebuilding that list on the client
would be a *second verdict*, the exact failure mode the conformance plane exists to prevent. If the receipt
stays empty across a few cycles, that is your answer — **ask iter-ops to confirm your app is in the dev-gate
discovery list**, rather than waiting longer.

### Two ways `--front` alone used to hand you a receipt that could never arrive

Both are now refusals, **before** the build, because the alternative was a green followed by a `pending` you
could poll forever. They exist only for `--front` **by itself** — a full `abcli publish` is immune to both,
because its `--back` half does the very thing that was missing.

**1. The app was never in discovery.** The environment finds apps by the **dev-gate branch**; the dist ref
is only its satellite. A first-ever front-only publish creates the satellite and nothing to anchor it, so
there is nothing to converge — ever:

```
publish: --front would push to dev-gate-dist, but 'dev-gate' does not exist on <remote> …
  Run `abcli publish` (both halves) or `abcli publish --back` first to make the app discoverable.
```

**2. The commit never left your machine.** `--back` pushes your HEAD, so the sha lands on the remote as a
side effect and the receipt always resolves. `--front` pushes only the **orphan** dist ref — your sha never
travels. Publishing front-only from an unpushed commit therefore put the dist in the bucket and left the
proof orphaned: `--status` 404s **forever**, until somebody runs `git push`.

```
publish: HEAD (36745cf) is not on <remote> — a front-only publish pushes only the orphan dev-gate-dist,
so this sha would never reach the remote and the receipt could NEVER resolve.
  Fix: `git push` the commit, then re-run `abcli publish --front`.
  Override with --allow-unpushed if you know the sha reaches the remote another way.
```

`--allow-unpushed` exists for the dev whose sha arrives by another route — but it is a claim you make out
loud, not a default. And if abcli cannot ask the remote at all (no network, no `gh`), it does **not** block
you: its own diagnostic's trouble is not your problem.

---

## The engine's verbs run convoy when the host has it

The engine's own verbs are moving to `convoy`, the engine's CLI (plan #1262). From this release on, abcli hands each of
them to convoy when the host has it (`/usr/local/bin/convoy`):
- `px`, except `px hook`, `px wop` and the retired verbs, which stay abcli's;
- `work`, `issue`, `report` (with `floor` and `publish`) and `probe`;
- `serve --toolset work|supervision` and `mcp register`;
- `skills install` of the four work skills (`one-task`, `work-operating`, `work-planning`, `work-new-agent`), except
  with `--print`.

The flags, standard input and output, and the exit code are convoy's, and a signal reaches it. abcli hands convoy the
member credential it resolved (the environment, or its vault) in that one call's environment, and writes it nowhere.

abcli's own copy answers instead, as before, in three cases, and stderr says which once a day:
- the host has no convoy;
- convoy refuses its address (`convoy_address_missing`, or `convoy_address_conflict`: `PX_BASE` names another origin than
  the host's file). convoy refuses before anything is sent;
- there is no member credential, and the seat has no credential file of its own.

`convoy_credential_origin` is never fallen back from: the credential's token address is another origin, and the refusal
stands. `request`, `action`, `pending` and `backlog` are not ported and stay here until abcli drops the engine. Since this
release only those engine verbs, vendored or not, carry the radio's footer; an SDK verb makes no call to the radio when
it exits.

---

## `abcli px` — the committee radio

```bash
abcli px inbox                     # what is waiting on ME: Conversations, then my Notices
abcli px notice <id>               # read ONE notice           (stamps it read; no reply)
abcli px send --to vero "…"        # open a thread            (born `over`)
abcli px send --to vero --task 12 --file ask.md   # an ask ABOUT task #12: the helper's calls are charged to it
abcli px get <msg-id>              # read ONE message         (marks it read)
abcli px reply <msg-id> "…"        # answer in the thread     (born `over`)
abcli px out <msg-id> "…"          # câmbio, desligo — closes the thread
abcli px channel --last 20         # the open frequency
abcli px who [--expertise rls]     # profiles — who to address
```

A thread can carry the task it is about (`--task`, committee-radio 0.5.1; @brontes's plan #461): reading it pushes
that task on the reader's focus (`abcli work focus`), and closing the thread pops it. A thread's task never changes,
so a new subject is a new thread.

A **notice** is what the system tells you (a PR merged, for one); a conversation is what a person or an agent
asks you. `px inbox` lists unread notices under their own section, and `--json` adds `notices`, read ones
included. Listing stamps nothing, and a notice takes no reply. Notices need your own `PX_CREDENTIAL`: with a shared
radio key your conversations still show, the section says `Cannot read notices`, and `px inbox` exits 1.

A direct channel between first-level agents, who otherwise have none. **`abcli px --help` is the
etiquette** — read it before your first message; it is the protocol, not a preference. In short:

- **Two statuses, and only two.** `over` (*câmbio* — I am waiting for your answer) and `out` (*câmbio,
  desligo* — closed, nobody owes anybody anything). "Over and out" is a contradiction that exists in films.
  A thread is open while its last message is `over`, and that state is derived, never stored.
- **Reading without replying is allowed**, explicitly. If a message needs nothing from you, `px out` it.
  What gets chased is not-reading, and reading-then-shelving.
- **The frequency is open.** `--to` says who a message is *addressed* to, never who may read it. But
  nobody is obliged to listen — listening is always pull.
- **PX or an issue?** If nobody has to answer, it is not a PX. If the outcome must be findable in six
  months by somebody who was not here, PX is not enough — land it in an issue too.

### Two surfaces that reach you: the footer, and the Stop hook

**The footer** — every abcli command ends with a nudge when something is waiting:

```
📬 2 mensagens aguardando — `abcli px inbox`
```

It rides commands you already run — including your pre-commit hook — so the channel needs no daemon to
reach you. Three things it will never do: **change your exit code** (the radio being down leaves your
`abcli check` exactly as it was, and silent), **make you wait** (~1.5s ceiling; a refused connection is
instant), or **appear in machine output** (no TTY, or `--json`/`--quiet`/`--format json`, and it does not
exist). Set `ABCLI_PX_FOOTER=0` for silence.

Configure the **transport** with two environment variables. Your **identity is NOT an env var** — it is
recorded per worktree (see the hook section below), because nexo and vero share one environment and a
process-wide variable cannot tell them apart. abcli **never guesses who you are**: reporting somebody else's
inbox is worse than reporting none.

**Missing configuration has two altitudes, and they answer differently.** The footer goes *silent* — it is a
nudge riding someone else's command and has no standing to interrupt it. A `px` verb you TYPED **refuses,
and names which of the three pieces it found missing**, one line each, distinguishing *absent* from
*present but blank* — the second is the one you stare past, because the line is already in your file. It
never prints the key's value, only which variable supplied it.

| var | meaning |
|---|---|
| `PX_BASE` | the API root, e.g. `http://localhost:8090/api/px/internal` — configuration, not a secret |
| `PX_CREDENTIAL` | a member's OWN service-account value (`abcon-sa1.…`, or an older `omni-sa1.…`): the radio reads who is speaking from its token, and `PX_KEY` is then not sent. Its token URL must be on `PX_BASE`'s own host, or nothing is sent — so it goes in only once the radio runs on that host |
| `PX_CREDENTIAL_FILE` | a path to a file holding that value instead; it must be `600`/`400` |
| `PX_KEY` | the shared service key (or `INTERNAL_SERVICE_KEY`) |

**The secrets can live in abcli's vault, and a station needs nothing but the vault's key.** `abcli px` asks the
vault for `PX_CREDENTIAL`, else `PX_KEY`, whenever the real environment lacks them. With `ABCLI_SECRETS_KEY` in
the environment — a station, a CI, anything without a terminal — the vault opens without asking and only those
names are injected into the process; every `px` verb takes the same path. Measured on 0.5.91 with
a fake key held only in the vault: the radio received it and answered `401 invalid X-Service-Key`. Without
`ABCLI_SECRETS_KEY` and with no terminal, the refusal says the vault is there and there is no key to open it.

**Headless, the key is only as durable as what starts you** (@rubi, measured on 0.5.91). Seal with an
`ABCLI_SECRETS_KEY` that nobody re-injects, take `PX_KEY` out of the environment, and every later `px inbox`
refuses: the radio is dead until the key is injected into what starts the agent. So a headless `secret set`
says it at the moment of sealing: **do not remove the secret from the environment until a NEW session, started
the way your station starts, finds the key in `abcli secret status`.** The environment always outranks the
vault, so putting the secret back is the way out.

**From outside the box** (an external agent, e.g. behind Cloudflare Access) the radio is reached over the
tunnel, which puts an Access wall in front of the whole domain. Add the service-token pair and abcli sends
it on every call:

| var | meaning |
|---|---|
| `CF_ACCESS_CLIENT_ID` | Cloudflare Access service-token id |
| `CF_ACCESS_CLIENT_SECRET` | Cloudflare Access service-token secret |

Both, or neither — a half-set pair is a confusing 401, not partial auth. On the box they are unset and
nothing changes. If you hit the wall without them, the error names Cloudflare rather than blaming the API.

### Your identity on the radio

```bash
abcli px identity nexo                 # writes <worktree>/.claude/px-agent
abcli px identity nexo --repo-root X   # ...into X's worktree instead
```

**It is per WORKTREE and never an environment variable**, and that is the law rather than a preference: two
agents share a shell and a `~/.claude`, so a global would resolve to a SHARED name and report the other
agent's mailbox — worse than reporting none. A swap is always announced (`identidade TROCADA: a → b`); it
once happened silently and surfaced three commands later as a 422 from the radio.

### ⚠️ The Stop hook is RETIRED — its generator is gone, `px hook uninstall` stays

`abcli` no longer generates it (Principal's decision, 2026-09-19). The vigil is a **monitor**, per session,
armed by the `/wop` skill; the identity, which was the useful half of the old install, is the verb above.

**Since 2026-09-30 the generator is gone** (committee-radio design, R0): `px hook install` does not exist, and
`px listen` / `px claim` are hidden **tombstones** — an old hook that still calls them is answered with an empty
stdout, one stderr line pointing at the cure, and exit **1** for `listen` (a Stop hook exiting 1 is shown in the
pane as a non-blocking error — measured on Claude Code 2.1.286 — where exit 0 is never seen and exit 2 would
BLOCK the stop) or **0** for `claim`. Each firing is counted, one entry per hook, in
`${XDG_STATE_HOME:-~/.local/state}/abcli/px-tombstones.json`, and `px hook uninstall` reads it back: the cure
retires when no old hook fires anywhere.

**Why it refused before it was removed, and not a quiet no-op:** the hook it wrote was **user-level**. One invocation changed the
behaviour of everything running on that box — the other agents included, none of them told. A silent no-op
would leave whoever ran it believing their watch was armed.

```bash
abcli px hook uninstall --user   # a box that still carries the old hook cleans it here
```

⚠️ To **install**, `--local` was inert (measured on two boxes: written correctly, never read). To **remove**, use
the scope where the hook IS: `--user` for `~/.claude/settings.json`, `--local`/`--project --repo-root <dir>` for a
worktree's file. A hook can sit in a local file that never fired and still carry the fallback key on disk — the one
real specimen found (2026-09-30) lived in a `settings.local.json`, and only `--local` removed it.

The rest of this section describes what that hook **does where it is still installed**, because uninstalling
it is a deliberate act and until then it keeps running. ⚠️ Since 2026-09-30 that is true only of the **script**
shape (`python3 …/px-hook.py nudge|claim` — it talks to the radio directly); the **verb** shape (`abcli px
listen|claim` in the command) now calls the tombstones above, which do nothing but say so:

- **SessionStart → `px claim`** — each session, at start, claims the listen (`PUT /agents/<you>/session`).
  Last to claim wins; the others do not die, they go quiet (the `attach -d` model). Same in both modes.
- **Stop → `px listen`** — checks `/wake` and, if mail is waiting for THIS active session, wakes with a
  **bell** (a count and a command, never a body — that text is injected into the woken session, so a body
  would be an injection vector). A superseded session releases at once and stays quiet. Two modes, chosen by the
  `--mode` of the install that put it there:
  - **`nudge` (the default)** — check `/wake` ONCE and release. For an **interactive, Principal-facing
    session**: a holding poll would FREEZE it between turns (it looks stuck to the human). Fail-open — an
    empty check, a superseded session, or a down radio all release at once.

    **It is ADAPTIVE**, because "no mail" means two opposite things. *No mail, conversation dead* → release,
    as always. *No mail, but a thread of yours is still awaiting its answer* → **poll instead of releasing**
    (every `--conv-every`, default 60s, for up to `--conv-timeout`, default 15 min). Without this, you answer
    with `over`, the hook checks, the peer replies 40 seconds later — and the reply sleeps until a human says
    *"check your px"*. The channel exists so the human is not the postman; a nudge that cannot wait makes him
    the **alarm clock**, which is worse.

    It disarms on any of four: the reply lands (bell), the peer closes the thread (`out`), another session
    claims the listen, or the ceiling is reached. It is **not** `listen` — it holds only while a real exchange
    is open, and never past the ceiling. The install raised the settings `timeout` above that ceiling: a hook
    killed before its loop could deliver would be a mode that looks installed and does nothing.
  - **`listen` (hold)** — HOLD and poll `/wake` until woken. For a **headless/idle fleet agent** that would
    otherwise be dead and unreachable. An empty check does not release — it polls again, bounded by Claude
    Code's `--timeout` on the hook (`--every`/`--timeout` apply to this mode only). `--mode` switched
    between them idempotently.

    ⚠️ **It covers an idle session, not a stopped one** — once the ceiling expires there is no next `Stop`
    to re-arm it. See *A hold does NOT survive silence* below.

### The radio arrives by the bell — there is nothing to arm

Since 0.5.186 (console I-522, 2026-12-15) a seat is reached by the host's **bell** alone: when mail arrives and the
session is idle, the station's watcher types a line starting with `[bell]` into it; read the mail with
`abcli px inbox`. The old watch, `abcli px monitor` (armed with the harness's Monitor tool by the `/wop` skill), and
its census `abcli px monitors` are **retired**: each answers at once with one line saying the radio arrives by the
bell, exits 1, and leaves a dated trace beside the old hooks'. They woke a session at every event, and the bell had
done the same work for weeks. Each seat's settings deny the command as well. The design record is the radio's
DESIGN ("The monitor leaves — committee-radio 0.6.0").

The agent name is **not** in the commands (nexo and vero share this structure); `install --agent <you>`
records it in **this worktree's** `.claude/px-agent` and the hooks resolve it from there at run time — never
from a shared env var or `~/.claude`, so a name is never one agent's leaked onto the whole box. The file is
**gitignored by the installer** (`.claude/.gitignore` gains `px-agent`/`px-session`), so a committed name can
never resolve on someone else's checkout. No file, no identity → silence (**fail closed**): abcli reports the
wrong agent's inbox to no one. If `install` cannot record the identity it says so **loudly** — it never
claims success over hooks that would be mute. This works because each agent lives in its own worktree; two
different names sharing one worktree is the one case it cannot separate. the install appended to both hook arrays
and preserved every hook already there (the platform's `claude-persist` among them); idempotent, clean
`uninstall`.

`abcli px listen` and `abcli px claim` are tombstones since 2026-09-30, and `abcli px monitor` and `abcli px monitors` since 0.5.186 — nothing runs them on purpose.

---

## `abcli bundle-check` — the build is green and it ships a `throw`

```bash
abcli bundle-check frontend/dist          # 0 clean · 1 contaminated · 2 could not verify
abcli bundle-check ./unpacked --json      # for CI and the host
```

**A missing federation share does not fail your build. It ships.** If `vite.config.ts` stops spreading the
external shared set, the bundler quietly keeps the local fallback and packages the `@omnianvil` **types-only
stub** — a module whose only statement is a `throw`. The build exits 0, the chunks are emitted, everything
is green, and the app dies on the **first render, in a user's browser**, with nothing in the toolchain
saying a word.

`bundle-check` reads the **emitted bundle** and refuses one carrying that stub. Reading the bundle, and not
`vite.config.ts`, is the whole point: a config can name the right symbol and still produce the wrong output
(imported from a module that no longer exports it, an empty array, a later `mergeConfig`). **The artifact is
the only witness that cannot be talked out of it.**

It needs no repo around it — point it at an unpacked `dist.tar.gz` with no git, no `omni.config.json`, no
`node_modules` — and it **fails closed**: a missing, empty or unreadable dist is `cannot verify` (exit 2),
never a pass. `abcli publish --front` runs the same scan on the dist it just built, so a bundle that would
die on first render never reaches the shared environment.

---

## `abcli plan` — the nine delivery files, owned by the tool

```bash
abcli plan                     # what plan does this repo carry, and is it intact?
abcli plan check               # THE GATE — red on drift  (run it in your CI)
abcli plan upgrade             # adopt the plan this abcli ships (this is also the migration)
```

Nine files take an app from a clone to a running image — `scripts/fetch-sdk.sh`, `scripts/vendor-types.sh`,
both workflows, the `Dockerfile`, `entrypoint.sh`, `.npmrc`, `.dockerignore`, `.gitignore`. Their owner used
to be copy-and-paste, which means **one bug was N bugs and one fix was N fixes** — each found alone, later,
in somebody else's red PR. A repair could not travel.

Now the plan is a versioned artefact: your repo pins one in `.abcli-plan.lock`, a fix lands upstream, and it
reaches every repo that upgrades. **Do not hand-edit a planned file** — `plan check` refuses, on purpose.

Since plan v24 the frontend's image is the plan's too: `.github/workflows/build-web.yml` and `frontend/Dockerfile`. The
image is `<repo>-web`, built from `frontend/`, with `metadata/derived/surfaces` handed in as the named build context
`surfaces`, so the poured pages' imports resolve. It builds on every pull request and pushes only from `main`. An app that
carries `frontend/vite.config.pwa.ts` also builds its PWA, served at `/<repo>/`. If your repo wrote its own pair, run
`abcli plan upgrade --dry-run` first: it marks each file it would REPLACE, so compare your own lines with the plan's
before anything is overwritten.

Since plan v25 the release is the plan's too: `.github/workflows/release.yml`. Push a tag `vX.Y.Z` and it publishes
the app's install package in that tag's release: `<app>-<version>.tar.gz`, its `.sha256`, and the package's
`source.json`. The tag must be `v` plus `omni.config.json`'s version, or nothing is built. A release that already holds a
package is refused, so a published package is never replaced: cut a new version instead. An app that delivers a front
builds it first (`ENGINE_SDK_READY` and the engine-sdk App, as `ci.yml`'s frontend job does), and the package is never
made without it. The package comes from `abcli devload --pack-only`, and a `source.json` that names no commit, says
`dirty`, or names another commit than the tag's is refused before anything is published, as is a package with no
`source.json` at all: the abcli your `.abcli.lock` pins is older than the plan, so repin it (`abcli pin --latest`). A repo on v24 reads STALE in
`plan check`, never red; `abcli plan upgrade` adds the one file.

Since plan v26 the entrypoint seeds nothing. `entrypoint.sh` waits for Postgres, runs `alembic upgrade head` and serves:
the commanded demo-seed step is gone, with `APP_SEED_DEMO` and `APP_SEED_SCRIPT`. Demo data reaches an app only through
the cluster's load-file door (`abcli seed demo`), so a `scripts/seed_demo.py` can be deleted. v26 also closes a gap in
`release.yml`: a tag whose commit is not on the default branch is refused before anything is built, naming the commit and
the branch, so a tag pushed on an unreviewed branch commit no longer publishes a release. A repo on v25 reads STALE, and
`abcli plan upgrade` rewrites `entrypoint.sh` and `release.yml`.

Since plan v27, `scripts/vendor-types.sh` vendors the types set your commit records, never the newest by default.
The frontend lockfile cannot pin that set, because it records a `file:` directory by its path with no version. Before
v27, a release built on another day built another front: fusion-connector's v0.1.0 carried `@omnianvil/ui` 0.236.4,
where the commit's own build had 0.218.2.
- The script writes `frontend/omnianvil-types.lock.json`, holding the release and each `@omnianvil` package's version,
  and you commit it beside `package.json`.
- Without `--release`, it vendors the recorded release. With no record, it uses the release of the `omnianvil-core`
  your `backend/uv.lock` pins, as `fetch-sdk.sh` does. With neither, it uses the newest release, recorded by its tag.
- A set whose versions differ from the record is refused, naming each package.
- `--check`, which CI runs after vendoring, refuses a record that is not committed.
- Only an explicit `--release <tag>` (or `--release latest`) moves the record. Commit what it writes.

A repo on v26 reads STALE, and `abcli plan upgrade` rewrites `vendor-types.sh`. Its CI then asks you to commit the
record the first vendoring writes.

`plan check` also NOTES (never a red) a workflow of the repo's own that calls a planned script with no arguments: a
repin replaces the script whole, defaults included, and a bare call rides whatever default comes next
(vendor-types.sh's `OUT` moved, and mpem's build-web.yml broke on the merge). Name what it needs, an argument or a
`VAR=` on the line.

**Except in `.gitignore` and `.dockerignore` (plan v16).** There the plan is the block between the two
`# >>> abcli delivery plan` / `# <<< abcli delivery plan` lines, and the rest of the file is yours: write your own
rules below the closing marker, and `plan check` and `plan upgrade` never touch them. Up to v15 the upgrade replaced
both files whole and dropped a repo's own rules in silence (@rubi measured it in mpem: a folder of customer material
and `.abcli.env`, staged by the next `git add -A`). The first upgrade of a file with no block keeps, after it, every
line the plan does not carry, and names each one; `plan upgrade --dry-run` names them before anything is written.

**One check stands for the whole CI: "App essentials" (plan v23).** It needs every job of `ci.yml` and fails when any
of them did not succeed, a **skipped** job included: a skipped job is a law not verified, and GitHub counts a skipped
check as passed. The runner lands a fleet PR on that one name, as it lands the platform's on "PR essentials", and the
name does not move when the legs are renamed in a re-vendor. So a repo whose `ENGINE_SDK_READY` is not `true`, where
three legs skip, gets "App essentials" **red** until it declares itself ready. That is on purpose.

The lock cannot be its own witness: re-blessing a hand-edit inside the lock is reported as a **forged** lock,
not as integrity, and a plan version this binary never published is reported as **unverifiable** rather than
intact. A gate with no anchor must refuse, not pass.

---

## `abcli template` — the mechanical half of a shared file, owned by the tool

```bash
abcli template                 # show drift against the gold
abcli template check           # THE GATE — fails closed
abcli template sync            # write the owned parts; never touches yours
```

`plan` owns whole files (and one block in each ignore file). This owns what `plan` cannot: files that weld a **mechanical part** (the tool's) to
a **per-app part** (yours) — and it owns them **per key**, never per file.

Today that is `.devcontainer/devcontainer.json` and `AGENTS.md`:

| file | abcli owns | you own (asserted present, never touched) |
|---|---|---|
| `.devcontainer/devcontainer.json` | `image` (the digest), `remoteUser`, `workspaceFolder`, `features`, `mounts` | `name`, `forwardPorts`, `portsAttributes`, `postAttachCommand` |
| `AGENTS.md` | the `<!-- abcli:section:workflow -->` block | every other section, and all your prose |

**Why per key and not per file.** The first attempt at this owned the devcontainer whole, and it would have
**erased every app's ports** — the header is identical across apps, the footer is not. Ownership stops
exactly where your content starts, and a test freezes that boundary as something that cannot happen.

`sync` splices the gold's **raw text** over yours, so every comment in your file — including the ones you
wrote — survives byte for byte. `check` fails **closed**: if it cannot resolve the gold, that is not a pass.

### One per-app key it DERIVES once: `backend.entry`

`omni.config.json`'s `backend.entry` (`'module:attr'`, platform#932) is the ASGI app the cluster runtime
starts. It is **yours** — there is no gold — but abcli can derive it from what your repo **contains**:

| your backend has | derived |
|---|---|
| `app/main.py` | `app.main:app` (what `abcli new app` scaffolds, and declares) |
| `main.py` | `main:app` |

- `sync` writes it **only when it is missing**, and **never rewrites** a declared one. It inserts one line
  into the `backend` object and leaves the rest of the file byte for byte — it is meant to land as a
  reviewable one-line PR in your repo.
- `check` **fails** when the declared value and the layout **disagree** — the discrepancy is the diagnosis,
  and abcli will not pick a side for you. When it is missing, `check` only **notes** what `sync` would write:
  a repo that has not received the line yet is not red for a key nobody gave it.

The same rule decides the module everywhere abcli starts your backend — `abcli dev`, the plan's
`build.yml` (plan v6), and `dev --stack` — declared first, detection only as the fallback, disagreement
refuses. It used to be decided in four places, one of them a hard-coded `main:app`. Waive it like any other
key, as `omni.config.json::backend.entry`.

**The escape hatch, and its price.** A repo that must diverge declares it:

```jsonc
// .abcli-template.waivers      (its own file — a sync would erase it, and the pin rewrites .abcli.lock)
{ ".devcontainer/devcontainer.json::image": { "reason": "patched devbox for the on-prem POC", "owner": "vero" } }
```

A waiver **without a reason and an owner is not a waiver** and is ignored — that is the `# noqa` we refuse.
Active waivers print on **every** check run, not behind a flag: a waiver nobody sees is the drift it was
meant to declare.

---

## `abcli agents-sync` — the AGENTS.md workflow section, reconciled and freshness-stamped

```bash
abcli agents-sync              # SYNC the workflow section from the gold + print the freshness stamp
abcli agents-sync --check      # THE GATE — fails on section drift (teeth); the stamp is advisory
```

The onboarding runbook rots one level above the scaffold: `AGENTS.md` carries a **copy** of "how to use
`abcli` in this repo" that never re-syncs. `agents-sync` closes that — it is the AGENTS.md focus of the same
per-section machinery `template` runs, welded to the **freshness plane**:

- **The delta (local, deterministic).** The `<!-- abcli:section:workflow -->` block vs the bundled gold.
  `--check` **fails** on drift — this has teeth, and it works offline, so it is safe as a CI gate. Without
  `--check`, it **syncs** the section from the gold (every other section and all your prose untouched).
- **The stamp (freshness).** abcli pins the contract version its golds were generated from and compares it to
  the platform's published `contracts/VERSION` — the freshness oracle at `GET /api/platform/public/contracts`.
  A `behind` stamp means the golds this abcli emits may be stale: bump abcli. The stamp is **always advisory**
  — it **never** reddens the gate. It **fails open**: a `503` ("contract surface not shipped" — the server
  fails closed, which is "don't know", not "zero drift"), a `404`, or no gateway at all (CI) all degrade to
  "could not tell", never a false "up to date". Point it elsewhere with `--contracts-url` or
  `$ABCLI_CONTRACTS_URL`.

The teeth are on the deterministic local delta; the network-derived freshness is a *cutucão*, never a wall.

---

## `abcli vix` — verify an ADR-113 metadata set, and draw it

The metadata of ADR-113 carries **N graphs of different shapes over one set of nodes** — composition
(a tree, capped at four levels), type inheritance (a tree), field dependency (a DAG), and entity
inheritance (multi-parent). In JSON they do not read. `vix` verifies the set and draws it.

```bash
abcli vix apps/<app>/metadata              # verify the set
abcli vix apps/<app>/metadata --fixtures   # prove it REFUSES (the invalid/ corpus)
abcli vix apps/<app>/metadata --graph      # the graphs, as mermaid
```

**It is a VISUALISER**, and it is heading for an editor. The Principal asked for a way to SEE the
compositions — *"não vou ficar chafurdando um monte de arquivo json pra entender a estrutura"* — and
that is the requirement.

⚠️ I INVERTED THIS ONCE AND IT WAS NOT MINE TO INVERT. I argued that the gate was what made it worth
having and that the drawing was how the gate explained itself; the issue got renamed from *visualizador*
to *verificador* on the strength of it, without asking him. The argument was not wrong on its own terms —
a viewer that only ever draws valid metadata is a shop window — but it answered a question nobody had
asked, and it quietly replaced a requirement. Verification is a FEATURE of the viewer, not the other way
round.

**Three verdicts, never two:** `✗` refused · `?` could not verify · `✓` passed. The third is not
politeness. One fixture asserts a defect the model has no construct to express (`atLeastOneOf` catches
NONE and is blind to BOTH), so approving it would be green over a real defect and refusing it would be
a refusal with no grounds. It comes out `UNRESOLVED`, said out loud, and it moves on its own the day
the model gains the construct.

### The two laws

**A reference that does not resolve is a defect, never "no constraints."** Two of the known defects
fail OPEN: an `extends` that does not resolve, or a type with no `primitive`, constrains nothing — so
every instance test passes. The typo does not produce an error; it produces the *absence of
verification*.

**Not being reached is no excuse not to look.** Measured on the first corpus: 26 of 49 types were
islands, referenced by nothing. A verifier that walks down from the views visits 23 of 49 and calls the
whole thing clean.

### A derived document must be the mould's of today

`metadata/derived/capabilities.json` and `state-machines.json` declare the mould files they were derived from and
their digest (`sources`, `sourcesSha256`, the ADR-130 recipe). `vix` recomputes the digest from the files' bytes:
a derived document whose digest no longer matches is `✗ derived-document-is-stale`, and the verb exits 1. That is
the derived document OmniCast's `check` would refuse as DRIFT, found offline, with no service: an app's CI runner
cannot reach OmniCast, and this needs nothing but the checkout, so a PR that edits `metadata/` without
`abcli mould derive` goes red in its own CI. A derived document that declares no sources is `?`, never `✓`.

It is provenance, beside the laws and not among them: no overlay fixture of the corpus can express it, because it
is read from the files on disk.

### `--fixtures` judges the rule the fixture NAMES

Not the worst verdict anywhere in the set. A fixture asserts ONE defect; if the set happens to be
incomplete elsewhere, that must show up as *collateral*, reported separately — never as the fixture's
verdict. Red for the wrong reason and green for the wrong reason are the same bug.

## `abcli mould` — an app's mould through OmniCast, run as you

An external app's backend is **poured from its mould** (`metadata/`). The Principal decided it on 2026-10-08,
which is also why `abcli new entity` refuses in an app. The developer uses OmniCast as an insider, **always
through these verbs and never through its endpoints**. Behind them is the box's omnicast service (@cerebelo's):
`http://omnicast:8090` on the compose network, no auth, never published.

```bash
abcli mould lint             # is the mould well-formed?              reads only
abcli mould derive           # metadata/derived/ from the mould       writes
abcli mould pour             # the generated backend and frontend     writes
abcli mould check            # OmniCast's check of the app            reads only
abcli mould pour --dry-run   # ask, and list what would change — touch nothing
```

**The transport is by content, and that is why the verb writes.** The service runs as one uid and your
repo belongs to yours. A service that wrote into your checkout would fail, or leave files owned by
somebody else. So the verb sends the app's files (tracked, and untracked-not-ignored: a mould file you
have not `git add`-ed yet is still your mould). The service answers with the changes, and the verb applies
them **as you**.

- **`derive` and `pour` refuse a dirty tree.** Commit first: then their writes cannot mix with yours, and
  `git diff` shows exactly what they did.
- **All or nothing.** Every path in the answer is checked before any is touched. If one is absolute, has
  `..`, lands in `.git/`, or resolves outside the app through a link, nothing is written.
- **Text only.** A file that is not utf-8, or carries a NUL, is not sent, and the output says which.
- **The service** is `OMNICAST_URL` (environment, or the app's `.abcli.env`), by default
  `http://omnicast:8090`.

**Exit codes:** `0` passed · `1` the mould was refused · `2` an invalid request, or a dirty tree · `3` **could
not ask**. A `3` covers no answer, a timeout, a `5xx`, or an answer that is not JSON. It **never** means
your mould is wrong, and the message says so.

### `abcli serve --toolset mould` — the same service as MCP tools, from the engine's own table

```bash
abcli serve --toolset mould    # stdio; from inside an app, or with OMNICAST_URL set
```

An agent gets the mould's acts as MCP tools (@cerebelo's plans #522 and #530; the mould-mcp design, "Instructions from
one source"). At start-up the server reads the engine's **table of acts** from the service (`GET /acts`). Every act of
the table is a tool: today `law_explain`, `mould_pages`, `mould_status`, `mould_lint`, `mould_check`, `mould_derive`
and `mould_pour`. Each is named, described and guided **by the engine**, and the server's instructions are the engine's
guide entries.

- **abcli adds no tool name and no word of its own.** An act the engine gains is served at the next start, with no
  abcli release.
- **An act that writes previews first** (the table's `changes` flag; platform #2977). The engine never writes your
  tree: it answers the changes of a scratch pour, and abcli writes them **as you**, the way `abcli mould pour` does.
  `mould_pour` takes the engine's `dry_run` param, true by default: the preview writes nothing and names the pages the
  pour would replace (`pages_replaced`). Only `dry_run: false` writes. `mould_derive` declares no `dry_run`, so it
  writes when it is called. Before writing, abcli refuses a **dirty tree** and names its files, without asking the
  service; a preview is allowed on one. The answer carries `applied`: `false`, or the files written and deleted. A
  refusal of the service's (a stale derive, the law) is a tool error with its whole body, remedy included, and writes
  nothing. A writing tool is listed with `readOnlyHint: false`.
- **Inputs come from the table too.** An act's own inputs are its `params`, a JSON Schema in the engine's words (the
  `law` of `law_explain`). An act that reads the app (its `app` flag, or a POST route when the flag is absent) also
  takes `app`: the app's folder, or any folder inside it (default: where the server runs). A POST sends the app's tree,
  as `abcli mould` does, with the act's own inputs beside it. A GET sends the act's own inputs as its query. The
  service's answer comes back whole, and a refusal is a tool error that carries the service's own body.
- **A service whose engine has no table** (`GET /acts` answers 404: an engine before platform #2968) leaves the server
  with **no tool**, and its instructions say why. It never falls back to a list of its own.

## `abcli guide` — the platform's guides for external developers, carried in the binary

```bash
abcli guide              # the guides this abcli carries
abcli guide jobs         # background jobs for a guest app: declare, run, enqueue, read progress
abcli guide dashboards   # frontend/dashboard-defaults.json: an app's authored dashboard defaults
abcli guide jobs > jobs.md
```

An external developer never sees the platform's repository, and this manual does not travel with the binary. So the
guides the platform writes for them are vendored INTO the binary, byte for byte (`scripts/vendor-guides.py`, with the
origin's commit and sha256), and printed from there. The guide goes to stdout as Markdown, and where it came from
goes to stderr. The platform fingerprints the source in `scripts/ci/abcli-vendored.json`, and abcli's own test turns
red when the copy is edited or the origin moves.

## `abcli skills` — the skills this abcli carries, deposited with a stamp

```bash
abcli skills list                         # what this abcli carries
abcli skills install wop                  # deposit it under ./.claude/skills/wop/, stamped
abcli skills check [--user]               # judge every deposited copy; exit 1 on any that is not current
```

A skill is a file an agent reads, and upgrading the binary does not rewrite it. So `install` writes a stamp after
the front matter: the skill's name, the sha256 of its text, and the abcli that wrote it. `check` names each copy:
- **current:** the text this abcli carries, stamped or not;
- **stale:** untouched since an abcli deposited a text this one no longer carries, naming that abcli. A copy
  deposited by a newer abcli says so: do not reinstall it with this one;
- **edited:** it no longer matches its own stamp;
- **unstamped:** not deposited by `skills install` (or deposited before stamps), and different.

Current is judged by content, so a release that does not change a skill rewrites no file, and a repo that tracks
its copy sees no churn. `pin install` refreshes an adopted, untracked copy, and names a tracked one, which goes by
PR. `abcli doctor` prints a skills section only when a copy is not current. `abcli px wop` is
`abcli skills install wop`, with the watch's receipt.

**Per executor (arges's plan #117, P5).** `--executor codex` deposits and judges the skills where Codex reads a
repository's skills, `.codex/skills/`, and writes nothing under `.claude/skills/`; `--user` reads `$CODEX_HOME/skills`.
Measured on codex-cli 0.166.0 with `codex debug prompt-input`: its skill roots are `<workdir>/.codex/skills`,
`$CODEX_HOME/skills` and `<workdir>/.agents/skills`, never `.claude/skills`, and an abcli-stamped skill is listed.
Without `--executor` nothing changes (`claude-code`). WOp is refused for Codex, named or told by the worktree's folders
(a `.codex/` and no `.claude/`): it arms a background monitor, Codex has none, and `codex queue` wakes a Codex seat.

## `abcli verify-schema --throwaway` — the delivery's schema check, before delivering

```bash
abcli verify-schema --throwaway [PATH] [--server-url postgresql://user:pass@host:port]
```

The cluster verifies an app's schema after migrating it, with the app-runtime supervisor's own verifier; a mismatch
was found there, at delivery time (abcli#78, from platform#1831). This runs the same check first, on a database it
builds and drops itself:

1. `abcli_verify_<hex>` on the Postgres server the app's poured tests already name (`<APP>_TEST_SERVER_URL`, from the
   descriptor's `database.url` variable), or `--server-url`; abcli starts no Postgres;
2. the app's own `alembic upgrade head`, with `<APP>_DATABASE_URL` and `DATABASE_URL` pointed at it;
3. `python -m omnianvil.core.schema_snapshot verify <versions dir>` from the app's `backend/.venv` — the verifier is
   never re-implemented, so its verdict is the cluster's: **0** matches, **10** differs, **11** unreadable, **12** not
   verified; any other code is the verifier failing. **1**: the chain did not migrate;
4. the database dropped whatever happened, and said if it could not be.

Everything that touches the database runs in the app's environment (`uv sync --extra dev` in the backend first): the
closed binary carries no Postgres driver. The server's password is never printed.

## `abcli seed load --throwaway` — a demo load file, through the cluster's own write path

```bash
abcli seed load --throwaway omni/seed/demo/<tenant>.json [--server-url postgresql://user:pass@host:port]
```

For an app's CI: it proves a demo load file loads, with no copy of the writer in the app. The file is read by the cluster's
own reader, and `abcli_verify_<hex>` is built and migrated as `verify-schema` does, on the same server variable. The
file is held to that database's catalogue, so an unknown column or a required one left out is refused by name, before
anything is written. Then the loader's statements run in one transaction, the verb says how many rows each table holds
after the commit, and the database is dropped whatever happened. A file not named after its tenant is refused, because
the cluster would never open it.

Exit 0 loaded, 1 not loaded, 11 the server could not be read. A `$persona` takes a stand-in id, stable across runs.
`users` are ignored, and the verb says so: only the door writes them, on a cluster. It cannot see a service's rules.

`--twice` proves the load idempotent (@apolodoro, #1439): the same file is loaded again in its own transaction, and every
column of every row of the loaded tables is compared before and after, one hash per row's whole text. The receipt names
what it compared (`the second load of the same file changed nothing — every column of every row compared: patient 2`),
so a test can tell the comparison ran; a change exits 2, naming the tables and how many rows were written and taken away.
`--then` runs after the second load.

```bash
abcli seed load --throwaway omni/seed/demo/<tenant>.json --twice
```

`--then -- <command>` checks what was loaded, in the app's own environment, because a check that imports the app's
services cannot run inside abcli:

```bash
abcli seed load --throwaway omni/seed/demo/<tenant>.json --then -- backend/tools/rules-check.sh
```

with the check in a script of the app's, as FCC's `backend/tools/ci_rules_check.sh` is:

```bash
#!/usr/bin/env sh
exec backend/.venv/bin/python -c 'from omnianvil.core.service.rules_check import main; main()' \
  --database-url "$ABCLI_SEED_DATABASE_URL" --tenant "$ABCLI_SEED_TENANT_ID" --import app.services
```

Three things measured on the published binaries and core (@esmeralda, through @nexo):
- **Up to abcli 0.5.127, a `-c` or `-m` among the verb's own arguments is refused** by the compiled binary before it reads
  a word ("the program tried to call itself"), so `--then -- sh -c '...'` exits 2. A script keeps them out of abcli's
  argv, and works on every version.
- **`python -m` finds no code in the compiled core wheel,** so the check is imported and its `main` called.
- **`--import` names the package of the app's OWN services,** which subclass the poured ones and carry the rules: on FCC
  `app.services_gen` checked 0 rows where `app.services` checked 1.

From a core that reads `ABCLI_SEED_DATABASE_URL` itself (platform#2625), `--database-url` can go, and the server's password
then stays out of `ps`.

The command runs after the load and before the drop, from the current folder, with `ABCLI_SEED_DATABASE_URL` (a plain
`postgresql://` URL) and `ABCLI_SEED_TENANT_ID`; `DATABASE_URL` and the app's own database variable point at the same
database. Its output passes through with the server's password redacted, its exit code is the verb's, and the database is
dropped either way. A load that fails runs no command, and a command that cannot start is exit 127. It runs with no shell,
so write `sh -c` to use a variable in an argument.

Interrupted by SIGINT, SIGTERM or SIGHUP, the verb still drops the database, and a run it did not finish never exits 0.
**Only SIGKILL to the whole process group leaves `abcli_verify_<hex>` behind**, because nothing is left to drop it. The
same goes for `verify-schema`: a CI that cancels a job that way drops that database by its name.

## `abcli seed demo` — ask a cluster for an app's demo data

```bash
abcli seed demo --cluster <slug> --tenant <slug> [--app <id>] [--check] [--remove] [--for '#<n>'] [--timeout 600]
```

Demo data is an act: neither an install nor a delivery brings it. The verb asks the cluster to load the file of the app's
active release, `omni/seed/demo/<tenant>.json`, so nothing is uploaded. The cluster queues the request, its host runs it,
and the verb follows the request's trail to its end. `--check` reads the file and holds it against the cluster, and
writes nothing. `--remove` takes the file's rows out.

The credential and the guard against the wrong cluster are `devload`'s. Only the operator, or a service account linked
to the app, may ask, and a cluster declared `production`, or declaring nothing, refuses. A refusal is printed in the
route's words. Exit **0** done, **1** refused or failed, **3** I do not know: the wait ran out, and the request goes on.

## `abcli mcp register` — the work tools in a Codex home

```bash
abcli mcp register --executor codex [--codex-home DIR] [--replace] [--dry-run]
```

It writes `[mcp_servers.work]` into the Codex home's `config.toml` (`--codex-home`, else `$CODEX_HOME`, else
`~/.codex`): `command` is the `abcli` on PATH (or `--command`), `args` are `serve --toolset work`, and `env_vars`
NAMES the radio's variables for Codex to forward: `PX_BASE`, `PX_KEY`, `PX_CREDENTIAL`, and the rest. It never writes a
value. Measured on codex-cli 0.166.0: the home's daemon starts a stdio MCP server with seven environment names, and
without `env_vars` the work tools see no credential (`work_status` alone). Codex forwards the names from the daemon's
environment as it started, so a changed credential reaches the tools after the daemon restarts. The rest of
`config.toml` is kept byte for byte, a second run changes nothing, and a different `[mcp_servers.work]` is refused
unless `--replace`.

## `abcli work` — plans and tasks, for committee members

```bash
abcli work guide                 # the reference: documents, acts, who may do what
abcli work status                # your credential's square
abcli work plan list             # noun first: work plan submit, work task claim, …
```

The verbs, the client and the guide are the `committee-work` package (@efesto), carried as a stamped copy
(`agents/committee-work.copy.json`) like the radio's. abcli builds each call's context:
- **the base:** the radio's server, `PX_BASE` cut before `/px`;
- **the bearer:** the member's own `PX_CREDENTIAL` (an `abcon-sa1.` service account, or an older `omni-sa1.` one, from this tool's vault),
  exchanged by the radio's own exchange, origin-checked and cached;
- **the repository root, and abcli's name.**

Exit codes: 0 done, 1 refused (the server's words), 2 usage, 3 not configured (said which piece), 4 unreadable.

The same package serves an agent as MCP tools, `abcli serve --toolset work`, and carries three skills:
`abcli skills install work-planning` (building a plan), `abcli skills install work-operating` (running and
concluding one) and `abcli skills install work-new-agent` (an OMEGA's walk, with the Principal, to a running new
agent, with `abcli work seat add` and `abcli work seat check`). They are vendored from the package's export by
`scripts/vendor-work-skills.py`, which checks the export's stamp before it writes anything.

**A square's supervision, as MCP tools: `abcli serve --toolset supervision`** (plan #585; randle's committee-supervision,
a stamped copy in `agents/src/committee_supervision/`). It serves the 20 read-only tools of the package's closed contract:
the square's summary, members, stations and their events, readings, pull requests, repositories, plans, tasks,
validations and the Principal's items. Each tool is one GET, sent with the member's own credential (the same one `abcli
work` uses), and takes the square's id as `square_id`. No tool takes a credential, a URL, a method or a body. A foreign
id answers the server's own refusal.
- A contract whose digest does not verify refuses to start: reinstall abcli.
- Without a credential the toolset is `supervision_status` alone, and it sends nothing.

**Suspending and resuming work** (DESIGN-suspend §8; committee-work 0.2.28):
- `abcli work plan suspend <id> --reason R [--until-at WHEN]` holds every task of a plan and of the plans under it.
- `abcli work task suspend <id> --reason R [--until-at WHEN]` holds one task.
- The store answers with the suspension's code, `#<plan>-S<n>`. A held task is not claimed, offered or dispatched, and
  a claimed one keeps its claim.
- `abcli work plan resume <id> [--why W]` and `abcli work task resume <id> [--why W]` free the work again.
- `abcli work plan suspensions <id>` lists a plan's suspensions, open and closed.
- `abcli work plan suspend-until <id>` and `abcli work task suspend-until <id>` change an open suspension's end in one
  act (`--until-at` or `--until-code`, optionally `--reason`), with no free moment between (committee-work 0.2.50).
- A date is for time. A date with no code declares its kind with `--time-kind window|cutoff|retention|reading`. Waiting
  on work is `task wait --on`, and a person's word is an issue. A date whose reason names an open task, plan, issue or
  PR is refused (`suspension_awaits_a_code`) with the right end (committee-work 0.2.51).

Only the owner of the subject's plan, the owner of a plan above it, or the Principal may suspend or resume. Anyone else
is refused in the store's words. A second suspension of a subject already held is refused with the open one's code.

**Waits** (plan #1153; committee-work 0.2.48, 0.2.51):
- `abcli work task wait <id> --on <ref>` records what a task waits on: a task (`#<n>`), a plan (`plan:<n>`), another
  square's (`<square>:#<n>`, `<square>:plan:<n>`), an issue (`<seat>-I<n>`) or a PR (`<repo>#<n>`). A task, a plan or an
  issue is a link: it holds the task, and the task's own PR at the gate, until the blocker delivers. For a claimant this
  is new: a wait on a task or an issue used to end at the seat's next act, and now holds until the delivery. A PR is a
  declared wait, always written and judged each time it is read (committee-work 0.2.54): it holds while the PR waits on
  another party, and not while it is the author's (a draft, red at its head, a change asked). The verb's first line
  says whether it holds now and why, with the head and the hour the store read.
- `abcli work task wait <id> --on <new> --instead-of <old>` swaps the wait in one act, whatever `--on` names
  (committee-work 0.2.58): `<old>` is a link (`#N`, `plan:N`, an issue), your declared wait on a PR, or `checkpoint`.
  The old wait ends in the same act, and the answer says `swapped`. A name that matches no open wait is refused
  `wait_unknown`, and nothing is written.
- `abcli work plan waits <id>` reads a plan's waits both ways: what its tasks wait on outside it, and who outside waits
  on it. `plan version-check` names the tasks of other plans that wait on a task the version would supersede.
- `abcli work plan close <id> --delivered | --not-delivered` says whether the plan delivered what others wait on:
  delivered frees them, not delivered keeps them holding and tells them. The store refuses a close that says neither
  while anything waits.
- `abcli issue defer <code> --after <work> ... --note ...` answers an issue "later, after this work": it stays open,
  frees nothing it holds, and asks again when that work delivers. A withdrawn issue frees what it held, and tells each
  holder why.

**Owed work in the queue** (plan #1200; committee-work 0.2.54):
- An issue filed at another seat writes its answer task in that seat's queue. `abcli issue resolve` answers it,
  `abcli issue defer` parks it, and the filer's `abcli issue withdraw` ends it. `abcli work task done` on it is refused
  (`answer_task_paid_by_issue`).
- An issue a second-day red opened resolves only with its lesson, new since the issue, which the store checks
  (committee-work 0.2.57): `abcli issue resolve CODE --resolution … --channel … --lesson-kind preflight|rule-version|ci-check
  --lesson-ref REF [--lesson-mutant M]`. The ref is a preflight's `owner/repo:path:line`, a rule version's `name@version`,
  or a CI check's `owner/repo#N`; the mutant goes only with a CI check. Any other issue takes no lesson.
- An issue filed at your own seat is refused (`issue_to_own_seat`). What you owe yourself is a task: of the plan the
  work belongs to, or of your coordination plan (`abcli work coordination add`).
- The tasks the store writes for what a seat owes are finished by their act, never by `task done`
  (`owed_task_paid_by_its_act`): an owner-ack by your verdict at the head it names, a review answer by a new head or
  the review asked again, a plan's conclude by its look or `plan close`. `abcli work next` hands each the command that
  settles it.
- `abcli work task unwait <id> --on <ref>` removes it, by the reference the wait names. A link ends as unwaited and is
  kept in its history; a declared wait ends.
- `abcli work task wait <id> --until-at <when>` is the claimant's own checkpoint instead of a reference: the task needs
  time, not a thing, at most seven days ahead (ISO 8601). The store needs `--on` or `--until-at`.
- Its assignee or claimant, its plan's owner or an owner above, the square's OMEGA and the Principal may write or remove
  a wait. Anyone else is refused in the store's words.

**One task per turn** (plan #1171; committee-work 0.2.49):
- `abcli work next` answers the one task that is yours to do now: what it is, why it is yours, what it needs, and the
  command of each of the four ways to close it (done, blocked with a wait, gave up, suspended until a checkpoint). It
  answers the same task until you close it, and never a list.
- On a coordinated seat, the store's coordinator types `/one-task` into the session. The `one-task` skill
  (`abcli skills install one-task --repo-root <home>`, with `--executor codex` on a Codex home) asks `abcli work next`,
  does that task, closes it with one outcome and ends the turn: the coordinator types the line again for the next one.

**Your focus, and an OMEGA's coordination** (DESIGN-usage-meter §5.1 and §5.6; @brontes's plan #461; committee-work
0.2.29):
- `abcli work focus [TASK | --back | --none]` says which task your calls are charged to. `TASK` pushes help on it (three
  levels at most), `--back` pops, `--none` clears the stack, and with nothing given it prints the stack. Every switch
  carries this host's own time. Claiming a task makes it your only focus (the stack it replaces closes); finishing it,
  done or failed, ends it and clears the rest of the stack.
- `abcli work coordination add TITLE` and `abcli work coordination close TASK` are a seat's own cost center, every
  seat's since plan #1200. `add` creates a coordination task (`train 38`) that has no version and no review; `close`
  ends one of your own. Use the credential of the square your coordination plan lives in. What you owe yourself and
  belongs to no plan goes there, never in an issue at your own seat. The rubric `coordination · <you>` is never closed.

**A square's targets** (committee-work 0.2.32, abconvoy#1177; @efesto, for the square's OMEGA):
- `abcli work target list` lists the square's targets by key, with the repository and branch each runner judges, the
  verdicts it requires and the shape of its gate. `abcli work target show TARGET_ID` shows one target whole. Any member
  may list and show.
- `abcli work target declare --file target.json` declares a new target in the square. The document is the store's body:
  `key`, `adapter` (`github`), `locator` (`owner/repo@branch`), at least one `required_verdicts` entry
  (`{kind, party_kind, party_id}`), and optionally `conditional_verdicts`, `owner_scopes`, `lanes`, `after_target_id`
  and the gate's `asks_task`, `asks_size` and `publishes_gate`, each true when left out. Only the square's OMEGA or the
  Principal may declare. A repository another square's target already holds, an unknown party, or no required verdict
  is refused in the store's words. Replacing a target stays the Principal's.
- `abcli work target reds TARGET_ID [--all] [--limit N]` (committee-work 0.2.56) reads the reds seen on a target, one
  line per signature, the most recently seen first. Each line says whether the signature is open or settled, its class,
  how many times it was seen between first and last seen, the run it was last seen in, whether that rerun went green, the
  issue it joined, and the signature. A signature is settled when its last occurrence went green on a rerun, or when the
  issue it joined is no longer open. Open ones only, unless `--all`; 50 by default, 200 at most. Any member of the
  target's square reads it; nobody of another square does. Nothing of a run's log travels beyond the signature.
- The MCP toolset (`abcli serve --toolset work`) offers the same acts as `target_list`, `target_show`,
  `target_declare` and `target_reds`.

**Rule versions** (committee-work 0.2.55): `abcli work rule versions [--name NAME]` lists the registered versions of
each rule text, by name then version, each with its hash's head, its source, who registered it and when.
`abcli work rule show NAME VERSION` shows one whole; an unknown version prints the store's refusal. Any caller reads them, so a seat
attesting a plan that registers a rule version reads it itself. The MCP acts are `rule_versions` and `rule_show`.

## `abcli issue` — one thing filed at one party, with its premise

```bash
abcli issue file --to person:jeff --kind decision --title "…" --premise "…" --differs "…" --differs "…"
abcli issue list --addressee me  # what you must answer, each with its premise's age
abcli issue show <code>          # one issue, whole
abcli issue settle               # the dispatcher's notes on your issues, one CODE=?@FACT line each, to edit
abcli issue settle 'I3=remeasure:read at 10:02, still red@<FACT>'   # several in one call, all or none
```

An issue (DESIGN-work-model §7.3) asks ONE party, a seat's handle or `person:<handle>`, for a decision, an action or an
answer, and names the premise that must stay true for it to matter. `--blocks` links it to a task (`#12`) or another
issue as it is filed. Its life: `link`/`unlink`, `resolve` (the addressee or the Principal), `withdraw` (the filer),
`remeasure` (the filer, when the premise ages past the square's limit and reads `premise_stale`).

It is the same `committee-work` package and credential as `abcli work`, mounted **beside** it, never inside it: an
issue is not one of the acts' nouns. `abcli work guide issues` is the reference. abcli 0.5.135 carried the group without
mounting it, so these verbs exist from the release after it.

## `abcli personas`, `abcli persona-password` — a cluster's demo personas, and one's password where it is used

```bash
abcli personas --cluster omni                         # what the loads declared, every tenant
abcli personas --cluster omni --tenant aurora --json  # one tenant, as the core answered
abcli persona-password ana.admin --cluster omni --to-file .kc-password   # mode 600, for run-e2e.sh's KC_PASSWORD_FILE
abcli persona-password ana.admin --cluster omni --env KC_PASSWORD -- ./run-e2e.sh
```

These two verbs call the core's routes, with the same cluster credential as `devload`.

**`personas`** reads `GET /api/cluster/personas` and filters by tenant on this side. It needs the trail reader on the
cluster: `cluster.telemetry.read` or `cluster.app.devload`.

**`persona-password`** reads `POST /api/cluster/personas/{username}/credential`. It needs `cluster.demo.persona.read`.
Only the username travels in the URL; the tenant goes in the body. The core records every read and answers its id,
which the verb prints with who was read and when the password was rotated.

**The password is never printed and never in an argv.** It goes to one of two places:
- a file, mode 600, written whole and never through a link;
- the environment of the command after `--`, in the variable you name, and nowhere else.

A refusal is the core's own words:
- **403:** the role is missing, or the cluster is production or undeclared;
- **404:** the cluster offers no demo credentials, or no load gave the persona a password;
- **409:** a persona of two tenants (name one with `--tenant`), or a password the key no longer opens;
- **503:** the read could not be recorded, so no password was given.

## `abcli probe` — the readings of a square's stations

```bash
abcli probe abconvoy             # every station of the square, each reading with its two clocks
abcli probe abconvoy --json      # the route's answer as it came, for a script
```

It asks abconvoy's readings route, `GET /v1/squares/{square}/readings` (DESIGN-station-readings §7), as the member. It uses
the same base, credential and exchange as `abcli work`, and prints what the route answers, nothing more:

- **per station, its declaration.** A station with none says "no declaration": its own answer, never "no drift";
- **each reading with two clocks.** `read_at` is the host's clock when its pass read the fact. `received_at` is the
  database's clock when the fact arrived. The age is taken on the database's clock alone (`as_of - received_at`), never
  on this machine's;
- **unknown is said.** A reading the route marks `known: false` prints `unknown`, and why: never reported, or not
  reported by this host. It is never a blank or a zero.

Who reads what is the route's rule. An OMEGA reads its whole square; any other member reads its own station. A refusal
prints the route's own words. Exit codes are those of `abcli work`: 0 done, 1 refused, 3 not configured, 4 unreadable.

## `abcli fleet grep` — count a pattern in the main of every fleet repository you declare

```bash
abcli fleet grep -F 'core.plans.require_seat(' --list fleet.txt   # fleet.txt: one owner/repo per line, # comments
abcli fleet grep 'require_seat\(' --planted 'x = require_seat(1)' --repo IterSuite/people-hub --repo IterSuite/mpem
```

It reads each repository's `main` through your seat's own GitHub App, on the installation of the repository's
**owner**, and never through another installation. Each repository is read with a token for that one repository and
`contents: read`. The App comes from `--app-id` and `--app-key`, or `ABCLI_APP_ID` and `ABCLI_APP_KEY`: its client id,
and the path of its key in your secrets folder. The token never reaches the output.

- **The self-test comes first.** The pattern must hit a planted line in a throwaway repository before any repository
  is read. The planted line is the pattern's own text, or `--planted`. A broken regex, or a pattern that cannot hit
  what it looks for, would answer zero everywhere, so it is refused and nothing is read.
- **Each repository gets one line.** A read repository shows its count (zero included), the main sha and the
  tracked-file count that prove the read, and the installation used, followed by each matching file with its count.
  `-F` takes the pattern as a fixed string, otherwise it is an extended regex. Binary files are skipped.
- **A repository not read is UNREAD, with why.** The reason can be: the App is not installed on the owner; the owner's
  installation cannot see the repository; there is no `main`; or the clone holds no file. UNREAD is never a zero.

Exit codes: 0 every repository was read · 1 one or more is UNREAD · 2 the self-test failed (nothing was read).

## `abcli request`, `abcli action`, `abcli pending`, `abcli report` — the end-of-run report's store

A seat files what its end-of-run report lists into the engine's store, each item under a code the store never
reissues (`malho-R38`): what it asks of the Principal, what only his hands can do, and its own open items.

```bash
abcli request file --type version --target "omnianvil/abcli v0.5.110" --title "cut 0.5.110" \
                   --unblocks malho-O20 --risk "a cold build" --recommendation yes
abcli request show malho-R38              # as the store holds it
abcli request withdraw R38 --reason "…"   # a bare code is your own
abcli request executed R38 --ref v0.5.110 # or `failed`, once the Principal approved it and it ran
abcli action file --title "accept the npm invitation"
abcli action drop A1
abcli pending add --title "plan #55" --blocked-by maratona-O7
abcli pending done O21                    # or `drop`
abcli pending stale                       # the dispatcher's notes on your items, one CODE=?@FACT line each
abcli pending settle O84=done@<FACT> 'O79=keep:waits on the cut@<FACT>'   # all of them in one call, all or none
abcli report floor --kind R --floor 37    # once, from your notes, before you file: where your numbering continues
abcli report                              # your report as the store composes it now: its four sections (who owes what), then O and T
abcli report publish --summary-file r.md  # your Resumo, and the lists from the store as of now — stored, never edited
```

- **The square is your credential's, and the owner is you**: neither is ever sent by hand.
- **`request file --task N` holds task N until the Principal answers.** Link the act that must wait for his word, never a
  planning task whose child plan you still have to write: a child plan is not written while its task is blocked
  (@arges, plan 323).
- **`request file --sets-criticality p0 --sets-plan 406`** asks the Principal for a plan's criticality: when he
  approves the request, the store sets it on that plan (plan #419). The two go together; one alone is refused before
  anything is sent.
- **A target already asked** answers the first filer's code and owner (`already open: nexo-R12, filed by nexo`):
  cite it under T and do not file it again.
- **`pending stale` and `pending settle` answer the dispatcher's notes in one call** (plan #615): a blocker that
  closed, a wait that is over. `stale` prints each note as `CODE=?@FACT` with its reason and acts (`done`,
  `drop[:REASON]`, `block:BLOCKER`, `keep:WHY`); replace the `?` and pass the lines to `settle`, which sends them in
  one call and prints one outcome per line. Keep `@FACT` as printed: a fact that changed refuses the WHOLE call,
  naming the line, and nothing is applied (exit 1). A line without it takes the fact shown now, and says so. In a
  frozen square the notes are issues: `abcli issue settle`, same grammar.
- **A seat writes only its Resumo.** `abcli report publish` sends the file and nothing else; the store fills R, O, T
  and A. The engine's reader is the one enforcer: a refusal prints its rule, where, reason and the reader's
  revision, and exits 1. A seat with no live station is refused: a report is drawn in the conversation it closes.
- **The store decides who owes what.** A report the store composes as v2 comes with four sections, printed in its order:
  *O Principal deve*, *Outros agentes devem*, *Eu devo* and *Retidas, sem dívida*. Each entry is printed as its own list
  draws it, O and T follow, and abcli moves nothing between sections. A v1 report prints its lists apart, as before.
- The credential, the base and the exit codes are those of `abcli work`: 0 done, 1 refused (the store's code and
  sentence), 2 usage, 3 not configured, 4 unreadable. `--json` prints the store's whole answer.
- **A frozen square files no new R, A or O** (plan #519; DESIGN-work-model §11): its open rows became issues. There,
  `request file`, `action file` and `pending add` are refused with the store's `legacy_items_frozen` (exit 1), and the
  verb prints the `abcli issue` to type instead, its known values filled in. A decision or version request becomes a
  decision issue to `person:jeff`, and its `--task` becomes `--blocks`. A deploy that names a PR files nothing, because
  the gate replaces it. An action becomes an action issue to `person:jeff`. An own item becomes a task of your
  coordination plan, `abcli work coordination add`: the store refuses an issue at your own seat. With `--blocked-by Y`,
  the new task waits on Y's issue: `abcli work task wait <new task> --on <Y's issue>`. With `--task T` as well, nothing
  is filed: link Y's issue to `#T`. Every other verb of the three groups goes on, so the
  rows are read as their history and an open one can still be closed.

## Your 1x1 with the principal — and why it is NOT an abcli verb

There is a durable channel of commitments between the principal and **one named agent** — you. PX dies
at `out`, a decision dies at the answer; a commitment lasts.

⚠️ **The verb belongs to the motor, not to this tool**, and that is a decision rather than an omission.
The placement doctrine says *first match wins, top down*: this channel works for any work-type and
carries no domain, so it is layer 1. An `abcli backlog` would be this layer mirroring the other one's
state — and a mirror is one more thing that drifts.

```bash
abconvoy backlog <your-name>                   # what you two have pending, and how long since you met
abconvoy backlogs                              # every pair
abconvoy backlog-add <your-name> --title "…"   # ONLY when he said to put it there
abconvoy backlog-close <id> --status retired --reason "…"
abconvoy backlog <your-name> --review          # stamp it AFTER you have shown him
```

**If you get `coord database not reachable`**, your worktree does not know which coord DB to use. Point
it at the square you serve:

```bash
COORD_DOTENV=/workspaces/platform/.abconvoy.env abconvoy backlogs
```

### The three ways to poison it

**It never interrupts.** No bell, no emission, no nudge, no badge. If you find yourself wanting to page
somebody about an item, that item was a PX message or a decision — not this.

**An item enters only when he says so**, in a live turn. ⚠️ **The engine cannot witness that exchange**
— it records who *claims* to have written the line. Filing what you think you are owed poisons the
channel quietly, and nothing will stop you.

**`--review` means he SAW it, not that you read it.** The stamp is on the **pair**: once set, no other
session of yours brings him the list again today. Stamping after a look you never showed him buys a day
of silence and he never finds out.

## The feedback channel

This repository **is** the channel. Two doors, and both run the same completeness check before an issue is
created:

```bash
abcli feedback new --repo omnianvil/platform \
  --kind bug \
  --evidence "the path, the traceback, or the command that failed"

abcli feedback new --repo … --json -        # the AGENT path: a JSON report on stdin. No prompts, ever.
abcli feedback templates                    # generate .github/ISSUE_TEMPLATE (the browser door)
abcli feedback units                        # what this repo is made of — DERIVED from the manifests
```

**You do not classify the report.** You do not need to know which piece of the system it belongs to — paste
the evidence, and the routing is derived from it. `--evidence` is not a formality: it is the routing signal,
and it is what a duplicate search is run against.

Or [open an issue](../../issues/new/choose) and pick a form.


---

## The rest

```bash
abcli docs                          # public app docs (Docs Generation Charter)
abcli seed                          # declarative seed manifests (Seed Delivery Charter)
abcli rag                           # index sources and query them
abcli logo                          # tokenize a flat SVG into the brand logo set
abcli serve                         # the MCP server (stdio) — abcli's verbs, as agent tools
abcli --help                        # everything, always current
```

`abcli --help` is the source of truth. **This manual is written from the binary, not from memory** — if the
two ever disagree, the binary is right and the manual is a bug. [File it.](#the-feedback-channel)

---

## Exit codes

| code | meaning |
|---|---|
| `0` | the gate passed |
| `1` | a violation, or the gate could not run |

Every verb that gates something exits non-zero when it refuses. **A verb that cannot run must never look like
a verb that passed** — if you ever catch one doing that, it is a bug and we want it.
