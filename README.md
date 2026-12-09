# Redirecionador de Acesso — Hands-on Lab Cloudera AI (GitHub Pages)

Este repositório público tem como único objetivo fornecer uma **URL curta, amigável e com HTTPS válido** via **GitHub Pages** para redirecionar os participantes diretamente para o portal do **Hands-on Lab (HoL)** hospedado no **Cloudera AI (CAI)**, mantendo o repositório principal do laboratório privado.

## Endereço Amigável (GitHub Pages)

Compartilhe com os participantes do evento o link abaixo:

* **URL de Acesso:** `https://jcaseir0.github.io/cloudera-hol-sp/`

*(Ao acessar esse endereço, o navegador é redirecionado automaticamente para a aplicação ativa no Cloudera AI).*

---

## Estrutura do Repositório

```text
.
├── index.html   # Página leve de redirecionamento automático (meta refresh + JavaScript + link fallback)
└── README.md    # Documentação de uso e reutilização para novos eventos
```

---

## Como Reutilizar para Outro Hands-on Lab (HoL)

Sempre que um novo ambiente de laboratório for provisionado no Cloudera AI com uma nova URL de aplicação, basta atualizar o endereço de destino no arquivo `index.html` e realizar o `git push` para a branch `main`.

### 1. Localize e atualize o `index.html`

Substitua a URL antiga pela nova URL da *Application* gerada no Cloudera AI nos **três pontos destacados abaixo** (`<meta http-equiv="refresh">`, `window.location.replace(...)` e `<a href="...">`):

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <!-- 1. Atualize a URL de destino no atributo content abaixo -->
  <meta http-equiv="refresh" content="0; url=https://SUBDOMINIO.SEU-WORKBENCH.cloudera.site/" />
  <title>Redirecionando para o Laboratório Cloudera AI...</title>
  <script>
    // 2. Atualize a URL de destino no redirecionamento via JavaScript
    window.location.replace("https://SUBDOMINIO.SEU-WORKBENCH.cloudera.site/");
  </script>
</head>
<body>
  <p>
    Redirecionando para o ambiente do Hands-on Lab...
    <!-- 3. Atualize a URL no link manual de contingência -->
    <a href="https://SUBDOMINIO.SEU-WORKBENCH.cloudera.site/">Clique aqui caso não seja redirecionado automaticamente</a>.
  </p>
</body>
</html>
```

### 2. Publique a Alteração

Envie a atualização para o GitHub:

```bash
git add index.html
git commit -m "Update: atualiza URL de redirecionamento para o novo HoL"
git push origin main
```

O **GitHub Pages** atualizará a página pública automaticamente em cerca de 30 a 60 segundos, mantendo a mesma URL amigável (`https://jcaseir0.github.io/cloudera-hol-sp/`).

---

## Configuração do GitHub Pages (Caso Crie um Novo Repositório)

Se desejar criar uma nova URL amigável com outro nome de repositório:

1. Crie um repositório **público** no GitHub (ex.: `cloudera-hol-evento`).
2. Adicione o arquivo `index.html` acima na raiz da branch `main`.
3. No repositório, acesse **Settings** > **Pages**.
4. Em **Build and deployment**, selecione:
   * **Source:** `Deploy from a branch`
   * **Branch:** `main` e pasta `/ (root)`
5. Clique em **Save** e aguarde a publicação do endereço `https://<seu-usuario>.github.io/<nome-do-repositorio>/`.
