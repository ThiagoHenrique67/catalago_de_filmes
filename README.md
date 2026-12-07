# 🎬 Catálogo de Filmes

Página web desenvolvida em **HTML5** e **CSS3** que exibe um catálogo interativo de filmes em destaque e próximos lançamentos, reunindo cartazes, trailers oficiais incorporados, elenco principal, sinopses, datas e narração em áudio para acessibilidade.

---

## 📋 Funcionalidades

* **Tabela Semântica de Filmes:** Organização clara dos títulos dividida entre *Filmes em Destaque* e *Próximo Lançamento*.
* **Trailers Oficiais Incorporados:** Reprodução direta de vídeos do YouTube via `<iframe>` com atributos de segurança e permissões configurados.
* **Narração em Áudio (Acessibilidade):** Player nativo (`<audio controls>`) em cada filme para ouvir a sinopse narrada.
* **Efeito Hover no Cartaz de Lançamento:** Estrutura preparada com duas imagens sobrepostas (`catalogo__cartaz` e `catalogo__cartaz--hover`) para alternância visual ao passar o cursor.
* **Acessibilidade e Boas Práticas:** Uso de tags semânticas (`<header>`, `<main>`, `<section>`, `<table>`, `<caption>`), atributos `aria-label`, `scope="col"` nos cabeçalhos e metodologia **BEM** nas classes CSS[cite: 2].

---

## 🎥 Filmes Catalogados

| Filme | Categoria | Data de Lançamento |
| :--- | :--- | :--- |
| **The Batman** | Destaque | 03/03/2022 |
| **Homem-Aranha: Além do Aranhaverso** | Destaque | 17/06/2027 |
| **Cara-de-Barro** | Destaque | 22/10/2026 |
| **Vingadores: Doutor Destino** | Próximo Lançamento | 16/12/2026[cite: 2] |

---

## 🗂️ Estrutura de Pastas Esperada

Para que os estilos, imagens e áudios funcionem corretamente, mantenha a seguinte organização de diretórios:

```text
📦 catalogo-de-filmes
 ┣ 📂 src
 ┃ ┣ 📂 audio
 ┃ ┃ ┣ 📜 araranhaaudio.mp3
 ┃ ┃ ┣ 📜 barroaudio.mp3
 ┃ ┃ ┣ 📜 batmanaudio.mp3
 ┃ ┃ ┗ 📜 doutoraudio.mp3
 ┃ ┣ 📂 CSS
 ┃ ┃ ┗ 📜 global.css
 ┃ ┗ 📂 img
 ┃   ┣ 📜 cara_de_barro_cartaz.webp
 ┃   ┣ 📜 homem_araranha_lancamento.webp
 ┃   ┣ 📜 The_batman.webp
 ┃   ┣ 📜 unnamed.webp
 ┃   ┗ 📜 vingadores_doutor_destino.webp
 ┣ 📜 index.html
 ┗ 📜 README.md[cite: 2]