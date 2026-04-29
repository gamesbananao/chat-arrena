# App de Conversas

Aplicativo de conversas feito com React, Vite e Tailwind CSS.

## Publicar no GitHub Pages

1. Crie um repositorio no GitHub.
2. Envie este projeto para o repositorio.
3. No GitHub, abra `Settings > Pages`.
4. Em `Build and deployment`, selecione `GitHub Actions`.
5. Faça um push na branch `main`.
6. O workflow `.github/workflows/deploy.yml` vai instalar dependencias, gerar `dist` e publicar o site.

## Observacoes sobre chamadas

- Microfone e camera exigem HTTPS. O GitHub Pages usa HTTPS, entao funciona para permissao de midia.
- Este app usa `localStorage` como armazenamento e sinalizacao. Para usuarios em dispositivos diferentes, sera necessario um backend em tempo real para sincronizar contas, mensagens e chamadas.
- Em testes locais, use duas abas no mesmo navegador para simular duas contas.