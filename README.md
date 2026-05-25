# StreamGO 🎬

Landing page do serviço de streaming **StreamGO** — entretenimento sem limites.

## 📁 Estrutura do projeto

```
streamgo/
├── index.html        # Página principal
├── css/
│   └── style.css     # Estilos da página
├── js/
│   └── main.js       # Scripts (scroll, animações)
└── README.md
```

## 🚀 Como rodar localmente (VS Code)

### Opção 1 — Live Server (recomendado)
1. Abra a pasta `streamgo/` no VS Code
2. Instale a extensão **Live Server** (ritwickdey.LiveServer)
3. Clique com o botão direito em `index.html` → **"Open with Live Server"**
4. O site abre automaticamente em `http://127.0.0.1:5500`

### Opção 2 — Abrir direto no navegador
1. Navegue até a pasta do projeto
2. Dê duplo clique em `index.html`

## 🌐 Como subir no GitHub

### Primeira vez (novo repositório)

```bash
# 1. Inicie o Git na pasta do projeto
git init

# 2. Adicione todos os arquivos
git add .

# 3. Faça o primeiro commit
git commit -m "feat: landing page StreamGO"

# 4. Crie o repositório no GitHub (github.com → New repository)
#    Nome sugerido: streamgo-landingpage

# 5. Conecte e envie
git remote add origin https://github.com/SEU_USUARIO/streamgo-landingpage.git
git branch -M main
git push -u origin main
```

### Atualizações futuras

```bash
git add .
git commit -m "fix: descrição da mudança"
git push
```

## 🌍 Deploy gratuito (GitHub Pages)

Após subir no GitHub:

1. Vá em **Settings** do repositório
2. Clique em **Pages** no menu lateral
3. Em "Source", selecione **Deploy from a branch**
4. Escolha a branch `main` e pasta `/ (root)`
5. Clique em **Save**

Seu site ficará disponível em:  
`https://SEU_USUARIO.github.io/streamgo-landingpage/`

---

© 2025 StreamGO
