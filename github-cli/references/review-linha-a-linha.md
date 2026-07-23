# Revisão ancorada em linha

`gh pr review` posta um veredito sobre o PR inteiro e não ancora em arquivo/linha. Para isso, use a API de review comments.

## Pegar o SHA do head

Todo comentário de linha precisa do commit em que ele ancora:

```bash
SHA=$(gh pr view 42 --json headRefOid -q .headRefOid)
```

## Comentário solto numa linha

```bash
gh api -X POST repos/{owner}/{repo}/pulls/42/comments \
  -f commit_id="$SHA" \
  -f path="src/app.ts" \
  -F line=120 \
  -f side=RIGHT \
  -f body="Isso vaza a conexão quando o parse falha."
```

- `side=RIGHT` comenta a versão nova, `LEFT` a antiga.
- Para um intervalo, some `-F start_line=112 -f start_side=RIGHT`.
- `line` é o número da linha **no arquivo**, não no diff.

## Responder a um comentário existente

```bash
gh api -X POST repos/{owner}/{repo}/pulls/42/comments -F in_reply_to=<comment_id> -f body="..."
```

Listar para achar o id: `gh api repos/{owner}/{repo}/pulls/42/comments -q '.[] | "\(.id) \(.path):\(.line) \(.user.login)"'`

## Editar e apagar

```bash
gh api -X PATCH repos/{owner}/{repo}/pulls/comments/<id> -f body="texto corrigido"
gh api -X DELETE repos/{owner}/{repo}/pulls/comments/<id>
```

## Review completa em uma chamada

Um veredito mais vários comentários de linha, publicados juntos:

```bash
gh api -X POST repos/{owner}/{repo}/pulls/42/reviews --input - <<'EOF'
{
  "commit_id": "SHA_AQUI",
  "body": "Dois pontos antes de aprovar.",
  "event": "REQUEST_CHANGES",
  "comments": [
    {"path": "src/app.ts", "line": 120, "side": "RIGHT", "body": "vaza a conexão"},
    {"path": "src/db.ts", "start_line": 8, "line": 14, "side": "RIGHT", "body": "extrair para função"}
  ]
}
EOF
```

`event` aceita `APPROVE`, `REQUEST_CHANGES`, `COMMENT` — ou omita para deixar a review **pendente** (rascunho) e publicá-la depois com `POST .../reviews/<id>/events`.

## Ler o que já existe

```bash
gh pr view 42 --json reviews,latestReviews,reviewDecision,reviewRequests
gh api repos/{owner}/{repo}/pulls/42/reviews -q '.[] | "\(.user.login) \(.state)"'
```
