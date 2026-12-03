> ## Projeto descontinuado
>
> Vue 2 (2.6.11) + Vuetify 2.4 + vuex 3 + Vue CLI 4.5, projeto de estudo de 2021.
> Consome a API pública `dog.ceo` (`src/http-common.js`) — sem backend próprio,
> sem config de deploy e sem credenciais no repositório.
>
> - Dependabot: **196 alertas** abertos, sendo **21 `critical`**, em 64 pacotes
>   distintos. Nenhum é corrigível por bump isolado: são transitivos da árvore do
>   toolchain legado (Vue CLI 4 + `node-sass` 5).
> - Corrigir o `vue` exige Vue 2 → 3, e com ele cairia também o `node-sass`
>   (compilação nativa), o `vuex` 3 e a config do Vue CLI.
> - **Reativar significa reescrever sobre Vue 3 + Vite**, não atualizar dependências.

# dog-list

## Como baixar as depêndencias do projeto?
Basta abrir a pasta onde você instalou o projeto e rodar o comando 
```
npm install
```

## Como rodar o projeto?
Basta abrir a pasta onde você instalou o projeto e rodar o comando 

```
npm run serve
```

