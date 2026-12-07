# Site Batistela: regras do repositório

Site institucional da Batistela Gestão Empresarial (Astro, GitHub Pages). Fica fora da plataforma GADE: só aponta para os produtos dela. Conversa, textos e commits em português do Brasil.

## Início de cada sessão (obrigatório)

1. **Antes de qualquer tarefa, pergunte:** "Já finalizamos a conversa anterior? Tem o print da atualização dessas modificações no servidor?"
2. **Só avance** com um "sim", ou quando chegar o print mostrando que a última versão do GitHub está publicada no site. Se a resposta for não, ajude primeiro a concluir a publicação.
3. **Leia os registros, não a conversa:** este arquivo, `README.md` e `PENDENCIAS.md`. Resuma em poucas linhas o estado e o que está pendente, e então siga.
4. **Ao terminar**, atualize `PENDENCIAS.md` com o que foi feito e o que falta.

## Infraestrutura (regra de 02/11/2026, com uma exceção aqui)

A regra geral dos projetos de natasoledad e saulobatistela é não gastar minutos do GitHub Actions: nenhum workflow roda sozinho.

**Exceção deste repositório (decisão da responsável em 06/12/2026):** `.github/workflows/deploy-pages.yml` continua publicando o site a cada push na `main`. O repositório é público, e em repositório público o Actions não desconta da cota de 2.000 minutos. O site é estático, no GitHub Pages, sem VPS.

- Não criar outros workflows.
- Se o repositório virar privado, tirar o gatilho de `push` e deixar só o `workflow_dispatch`.
