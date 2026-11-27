# KODA Faltas Produto

Aplicação web progressiva (PWA) para controle individual de produtos em falta e solicitações de reposição.

## Publicação no GitHub e Vercel

1. Crie um repositório GitHub.
2. Envie **o conteúdo desta pasta diretamente para a raiz do repositório**.
3. No Vercel, importe o repositório.
4. Para esta aplicação estática, use:
   - Framework Preset: Other
   - Root Directory: `./`
   - Build Command: deixar vazio
   - Output Directory: `./`
5. Publique com HTTPS. O Service Worker e a instalação PWA dependem de contexto seguro.

## Arquivos principais

- `index.html`: aplicação.
- `manifest.webmanifest`: metadados e ícones PWA.
- `sw.js`: cache e funcionamento offline básico.
- `icons/`: ícones PWA.
- `firestore.rules`: regras do Firestore para revisão/publicação manual.
- `LICENSE.txt`: licença incluída na versão recebida.

## Firebase e segurança

A configuração Web do Firebase (`apiKey`, `authDomain`, `projectId`) é identificadora e normalmente fica visível no cliente. Ela não deve ser tratada como senha. A segurança depende das regras efetivamente publicadas no Firebase, Authentication, regras do Storage (se utilizado), restrições de API e App Check.

**Importante:** o arquivo `firestore.rules` incluído é uma cópia das regras presentes no ZIP recebido. O envio deste repositório não publica automaticamente essas regras no Firebase. Confira e publique-as separadamente no Console do Firebase ou pela ferramenta Firebase CLI, após revisão.

Não envie para o GitHub senhas, tokens privados, arquivos de Service Account, chaves privadas, backups com dados reais ou arquivos `.env` contendo segredos.

## Versão da aplicação

A aplicação recebida identifica-se como v1.5.1. Este pacote organiza os arquivos para publicação e completa os recursos estáticos básicos do manifesto PWA; não representa uma atualização funcional da lógica do aplicativo.

## Observações de teste

Teste login, cadastro, gravação e recuperação de dados no Firestore, sincronização entre duas contas, instalação PWA e atualização do cache no domínio publicado. O funcionamento offline de recursos que dependem de Firebase requer conexão e deve ser validado separadamente.
