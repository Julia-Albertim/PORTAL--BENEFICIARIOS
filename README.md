# 📘 Benner Beneficiários — Base de Conhecimento

Site estático com guia passo a passo do sistema Benner Beneficiários.

## 🚀 Como publicar no GitHub Pages (gratuito)

### 1. Criar repositório no GitHub
1. Acesse [github.com](https://github.com) e faça login
2. Clique em **New repository**
3. Nome sugerido: `benner-beneficiarios-guia`
4. Deixe como **Public**
5. Clique em **Create repository**

### 2. Fazer upload do arquivo
1. Na página do repositório, clique em **Add file → Upload files**
2. Arraste o arquivo `index.html` para a área de upload
3. Clique em **Commit changes**

### 3. Ativar o GitHub Pages
1. Vá em **Settings** (engrenagem no topo do repositório)
2. No menu lateral, clique em **Pages**
3. Em **Source**, selecione **Deploy from a branch**
4. Branch: **main** | Pasta: **/ (root)**
5. Clique em **Save**

### 4. Acessar o site
Após 1-2 minutos, seu site estará disponível em:
```
https://SEU-USUARIO.github.io/benner-beneficiarios-guia/
```

---

## 🎬 Como adicionar seus vídeos

Nos boxes de vídeo de cada passo, há um `<video>` comentado. Para ativar:

### Opção A — Vídeo no próprio repositório (recomendado para vídeos pequenos < 25MB)
1. Faça upload dos vídeos `.mp4` no repositório
2. No `index.html`, substitua o box de vídeo por:
```html
<video controls style="width:100%; border-radius:8px;">
  <source src="videos/passo1-modulo.mp4" type="video/mp4">
</video>
```

### Opção B — YouTube/Vimeo (recomendado para vídeos maiores)
Substitua o `video-box` por um iframe:
```html
<div style="aspect-ratio:16/9; border-radius:8px; overflow:hidden;">
  <iframe width="100%" height="100%"
    src="https://www.youtube.com/embed/SEU_VIDEO_ID"
    frameborder="0" allowfullscreen></iframe>
</div>
```

---

## ✏️ Como adicionar novos módulos

1. Copie um bloco `<div class="page" id="page-NOME">...</div>` existente
2. Altere o `id` para um nome novo (ex: `page-reembolso`)
3. Adicione um item no menu lateral:
```html
<div class="menu-item" onclick="showPage('reembolso')" data-page="reembolso">
  <div class="icon">💰</div> Reembolso
</div>
```
4. Adicione um card na tela inicial:
```html
<div class="card" onclick="showPage('reembolso')">
  <div class="card-icon">💰</div>
  <h3>Reembolso</h3>
  <p>Solicitar reembolso de procedimento</p>
</div>
```

---

## 📁 Estrutura sugerida do repositório
```
/
├── index.html          ← site principal
├── videos/
│   ├── passo1-cadastro.mp4
│   ├── passo2-plano.mp4
│   └── ...
└── README.md
```
