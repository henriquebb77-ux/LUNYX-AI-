LUNYX AI — projeto inicial integrado

O que já está no projeto:
- Interface responsiva para celular e computador
- Conversa com histórico em memória durante a sessão
- Backend /api/chat conectado ao binding Workers AI
- Manifesto PWA para instalação quando publicado

IMPORTANTE:
Este projeto ainda NÃO está publicado e não foi testado na sua conta.
Para o cérebro funcionar online, é necessário publicar o Worker no Cloudflare
e habilitar Workers AI. O uso pode ter limites e custos; peça ajuda a um
responsável para revisar qualquer configuração de cobrança.

Arquivos:
- public/index.html: interface
- src/index.js: backend e chamada ao modelo
- wrangler.jsonc: configuração do Cloudflare
