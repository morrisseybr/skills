# Busca, JSON e API crua

## Dois níveis de busca

- `gh issue list --search`, `gh pr list --search` — dentro do repo alvo, com os filtros nativos (`--label`, `--assignee`, `--state`) combináveis.
- `gh search issues|prs|repos|code|commits` — GitHub inteiro, com `--owner`/`--repo` para restringir.

Ambos aceitam a sintaxe de qualificadores da busca web na string de query.

## Negação de qualificador

O hífen inicial seria lido como flag. Separe a query com `--`:

```bash
gh search issues -- "crash -label:bug"
gh search issues --owner cli -- "-label:wontfix -author:app/dependabot"
```

## Qualificadores mais usados na query

`is:open` `is:closed` `is:merged` `is:draft` `no:assignee` `no:label` `no:milestone`
`author:x` `assignee:x` `mentions:x` `commenter:x` `involves:x` `review-requested:x` `reviewed-by:x`
`label:"help wanted"` `milestone:"v1"` `in:title` `in:body` `in:comments`
`created:>2026-01-01` `updated:<2026-06-01` `closed:2026-01-01..2026-03-01` `merged:>=2026-05-01`
`comments:>10` `reactions:>50` `interactions:>100`
`sort:created-asc` `sort:updated-desc` `sort:comments`

## Flags de `gh search issues`

`--app` `--archived` `--assignee` `--author` `--closed` `--commenter` `--comments` `--created`
`--include-prs` `--interactions` `--involves` `--label` `--language` `--limit` `--locked`
`--match {title|body|comments}` `--mentions` `--milestone` `--no-assignee` `--no-label`
`--no-milestone` `--no-project` `--order {asc|desc}` `--owner` `--project owner/número`
`--reactions` `--repo` `--sort` `--state {open|closed}` `--team-mentions` `--updated`
`--visibility {public|private|internal}`

## Flags de `gh search prs`

Tudo acima, mais: `--base` `--head` `--draft` `--merged` `--merged-at`
`--checks {pending|success|failure}` `--review {none|required|approved|changes_requested}`
`--review-requested user` `--reviewed-by user`.

```bash
gh search prs --owner minhaorg --review-requested @me --state open --checks success
gh search prs --owner minhaorg --merged-at ">2026-07-01" --sort updated
```

## Flags de `gh search repos`

`--owner` `--language` `--stars` `--topic` `--visibility` `--archived` `--forks` `--license`
`--created` `--updated` `--match {name|description|readme}` `--sort {forks|help-wanted-issues|stars|updated}`.

## `--json` + `--jq`

`--json` sem argumento lista os campos disponíveis do comando. `--jq` roda jq embutido (sem instalar nada); `--template` roda Go template.

```bash
gh issue list --json                                        # descobre os campos
gh issue list --json number,title,labels \
  --jq '.[] | select(.labels | any(.name == "bug")) | "\(.number) \(.title)"'
gh pr list --json number,title,reviewDecision \
  --template '{{range .}}{{tablerow .number .title .reviewDecision}}{{end}}{{tablerender}}'
```

Campos de issue: `assignees author blockedBy blocking body closed closedAt closedByPullRequestsReferences comments createdAt id isPinned issueType labels milestone number parent projectCards projectItems reactionGroups state stateReason subIssues subIssuesSummary title updatedAt url`

Campos de PR: `additions assignees author autoMergeRequest baseRefName baseRefOid body changedFiles closed closedAt closingIssuesReferences comments commits createdAt deletions files fullDatabaseId headRefName headRefOid headRepository headRepositoryOwner id isCrossRepository isDraft labels latestReviews maintainerCanModify mergeCommit mergeStateStatus mergeable mergedAt mergedBy milestone number potentialMergeCommit projectCards projectItems reactionGroups reviewDecision reviewRequests reviews state statusCheckRollup title updatedAt url`

Funções úteis de `--template`: `tablerow`/`tablerender`, `timeago`, `timefmt`, `truncate`, `join`, `pluck`, `hyperlink`, `autocolor`.

## `gh api`

Autentica sozinho e resolve `{owner}`/`{repo}` a partir do repositório atual.

```bash
gh api repos/{owner}/{repo}/issues/123/sub_issues
gh api repos/{owner}/{repo}/issues/123/dependencies/blocked_by
gh api repos/{owner}/{repo}/issues --paginate --slurp -q '[.[][] | .number]'
gh api -X POST repos/{owner}/{repo}/issues/123/labels -f labels[]=bug -f labels[]=p1
gh api graphql -f query='query($o:String!,$r:String!){repository(owner:$o,name:$r){issues(first:5){nodes{number title}}}}' -F o=cli -F r=cli
```

Flags: `-X` método, `-f` campo string, `-F` campo tipado (`@arquivo` ou `@-` lê de arquivo/stdin), `-H` header, `--paginate` (+`--slurp` para juntar páginas num array), `-q` jq, `--cache 1h`, `--silent`, `--include`.

Consultas repetidas e caras merecem `--cache 10m`.
