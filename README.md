# integrado

Pequeno projeto com o jogo da forca.

Como subir este diretório para um repositório GitHub (opções abaixo):

1) Usando `gh` (GitHub CLI) — recomendado:

```bash
# entre na pasta do projeto
cd /home/noel/projects/integrado

# inicialize git se necessário
git init
git add .
git commit -m "Initial commit"

# cria e faz push (pode escolher --public ou --private)
gh repo create integrado --public --source=. --remote=origin --push
```

2) Sem `gh` (manual via site):

```bash
cd /home/noel/projects/integrado
git init
git add .
git commit -m "Initial commit"

# depois criar o repo em https://github.com/new (nome: integrado), então:
git remote add origin https://github.com/SEU_USUARIO/integrado.git
git branch -M main
git push -u origin main
```

3) Se preferir SSH substitua a URL do remote por `git@github.com:SEU_USUARIO/integrado.git`.

Quando terminar, compartilhe o link do repositório e eu verifico.
