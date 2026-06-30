---
name: commit-auto
description: Use sempre que Fabiana pedir para fazer commit automático neste projeto — gatilhos como "commit automático", "faz commit", "salva no github", "sobe pro git", "commita e dá push", "manda pro git". Faz git add -A, gera mensagem em pt-BR, commita e dá push na branch atual.
---

# Commit automático

Quando esta skill for invocada, faça o fluxo abaixo neste repositório, na ordem,
parando e avisando em pt-BR se algo der errado.

## Passos

1. **Verificar mudanças**: rode `git status --porcelain`.
   - Se a saída estiver vazia → avise "Nada para commitar — a árvore de trabalho está limpa." e **pare**.

2. **Stagear tudo**: `git add -A`.

3. **Gerar a mensagem de commit**: use `git diff --staged --stat` (e `git status`)
   para escrever uma mensagem curta em **português (pt-BR)** que resuma o que mudou
   (ex.: "Atualiza componente de checkout e corrige labels"). Se não der para
   resumir, use o fallback `Atualizações do projeto`.

4. **Commitar** com a assinatura padrão. Exemplo:
   ```bash
   git commit -m "$(cat <<'EOF'
   <mensagem gerada aqui>

   Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>
   EOF
   )"
   ```

5. **Push**: detecte a branch atual com `git rev-parse --abbrev-ref HEAD` e rode
   `git push origin <branch>`.
   - Se não houver remote/upstream configurado, **não falhe silenciosamente**:
     avise que o commit foi feito localmente mas não há remote para push, e pare.

6. **Reportar** um resumo: branch, hash curto do commit, arquivos alterados e
   status do push.

## Observações

- Em projetos hospedados na Vercel, o `push` dispara **deploy automático** — avise
  isso no resumo quando for o caso.
- Os próprios arquivos desta skill (`.claude/skills/commit-auto/`) entram no commit
  na primeira vez — isso é esperado.
- Nunca use `--no-verify` nem pule hooks; se um hook falhar, investigue a causa.
