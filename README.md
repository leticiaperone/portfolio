# Portfólio · Letícia Perone

Página de portfólio em uma rolagem só, com animações. É um site estático: não precisa de instalação nem de build.

## Estrutura

```
index.html            a página
assets/img/           fotos dos eventos, tela do portal e capa do vídeo
assets/video/         vídeo de fundo da abertura e vídeo do portfólio
robots.txt            pede aos buscadores para não indexar
.nojekyll             faz o GitHub Pages publicar os arquivos como estão
```

## Como publicar no GitHub Pages

1. No GitHub, crie um repositório novo (por exemplo, `portfolio`).
2. Clique em **Add file > Upload files** e arraste **todo o conteúdo desta pasta**: `index.html`, `README.md`, `robots.txt`, `.nojekyll` e a pasta `assets`.
   - O `.nojekyll` começa com ponto e pode ficar oculto no computador. Se ele não for, tudo bem: o site funciona sem ele.
3. Clique em **Commit changes**.
4. Vá em **Settings > Pages**. Em **Branch**, escolha `main` e a pasta `/ (root)`, e clique em **Save**.
5. Em um ou dois minutos, o endereço aparece no topo da mesma tela: `https://SEU-USUARIO.github.io/portfolio/`.

## Domínio próprio (opcional)

Em **Settings > Pages > Custom domain**, digite o domínio (por exemplo, `leticiaperone.com.br`). Depois crie no seu registro de domínio os apontamentos que o GitHub indicar.

## Ajustes rápidos no `index.html`

- **Trocar a foto da credencial:** substitua o arquivo `assets/img/foto.jpg` por outra foto quadrada, com o mesmo nome.
- **Print do case 03 (lançamentos online):** salve a imagem como `assets/img/lancamento.jpg`. Procure `<div class="ph-empty">Insira aqui um print de live ou de página de lançamento</div>` e troque por `<img src="assets/img/lancamento.jpg" alt="Lançamento online">`.
- **WhatsApp:** o número está nos dois links `https://wa.me/5511918202684`. A mensagem pronta vem logo depois de `?text=`.

## Privacidade

No plano gratuito do GitHub, o Pages só funciona em repositório público. Isso significa que qualquer pessoa que encontrar o repositório consegue ver os arquivos, inclusive as fotos e os vídeos. A página pede aos buscadores para não indexá-la, mas isso não é uma senha.
