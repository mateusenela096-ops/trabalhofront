# Verde Vivo — Loja de Plantas (Trabalho Front-end)

Site estático desenvolvido com **HTML5**, **CSS3** e **Bootstrap 5**, simulando uma loja virtual de plantas ornamentais.

## 📁 Estrutura do projeto

```
.
├── index.html          # Página inicial — vitrine de produtos
├── selecionado.html     # Página de detalhes do produto selecionado
├── pagina2.html          # Cópia de selecionado.html (não referenciada pelo menu)
├── css/
│   └── style.css        # Estilos personalizados
└── img/                 # Imagens das plantas
    ├── monstera-deliciosa.png
    ├── suculenta-echeveria.png
    ├── samambaia.png
    ├── lavanda-provence.png
    ├── cacto-coluna.png
    └── orquidea.png
```

## ▶️ Como rodar

Não há dependências de build. Basta abrir `index.html` no navegador, ou
servir a pasta com qualquer servidor estático, por exemplo:

```bash
npx serve .
```

Ou publique diretamente pelo **GitHub Pages**, apontando para a branch
`main` (pasta raiz).

## 🛠️ Correções aplicadas para compatibilidade com o GitHub

- Renomeados os arquivos de imagem que continham espaços no nome
  (ex.: `Cacto Coluna.png` → `cacto-coluna.png`), evitando problemas de
  URL encoding e de case-sensitivity entre Windows e Linux.
- Substituídos os caminhos absolutos do tipo
  `file:///C:/Users/.../Trabalhofront/site-bootstrap/img/...` (que só
  funcionavam na máquina do autor) por caminhos relativos
  (`img/arquivo.png`), garantindo que as imagens carreguem em qualquer
  ambiente — GitHub Pages, Netlify, Vercel, etc.
- Adicionado `.gitignore` padrão para projetos front-end.

## 🔗 Tecnologias

- HTML5
- CSS3
- [Bootstrap 5.3.3](https://getbootstrap.com/) (via CDN)
