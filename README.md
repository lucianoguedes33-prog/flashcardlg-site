# Site Flash Cards LG — flashcardlg.com.br (versão final, NÃO publicado)

Montado em 01/01/2027 juntando os dois materiais aprovados por Luciano:
- `/` — site institucional dele (Flash_Cards_LG_Atualizada.html) como página principal da marca, limpo para publicação.
- `/ministerio-da-saude-2026/` — página de venda aprovada do Ministério da Saúde 2026 (6 cargos, botões Hubla).
- `/ministerio-da-saude-2026/<cargo>/` — 6 páginas por cargo (401–406), cada uma com o checkout Hubla exato.
- `/assets/` — capas, logo real, imagem de compartilhamento, vídeo de demonstração e pôster.
- `sitemap.xml` (8 URLs), `robots.txt`, `CNAME` (flashcardlg.com.br).

## O que foi removido/alterado no institucional
- Pix direto (QR Code, código copia-e-cola e telefone pessoal embutidos): removido por completo.
- Editor de catálogo/conteúdo (ferramenta local exposta) e botão "Editor local": removidos.
- Botões de compra levam a `/ministerio-da-saude-2026/` para escolher o cargo e pagar no checkout Hubla.
- Contato/WhatsApp pessoal removido; e-mail público do site: contato@flashcardlg.com.br (decisão de Luciano em 01/01/2027); termos de uso ligados no rodapé. O formulário de suporte continua enviando internamente para flashcardlg@gmail.com via FormSubmit (endpoint não visível ao aluno), caixa que Muse vigia a cada 10 minutos.
- Vídeo de demonstração servido de `/assets/` com pôster (antes apontava para arquivo fora do site).
- FAQ de pagamento/entrega atualizado (checkout seguro, acesso automático, 1 ano).
- Title/meta/Open Graph/canonical para https://flashcardlg.com.br/; sem destaque a garantia/reembolso.

## Passos restantes para publicar (dependem de login/decisão de Luciano)
1. Hospedagem gratuita — GitHub Pages (repositório público + esta pasta, custom domain flashcardlg.com.br, HTTPS) ou Cloudflare Pages (upload desta pasta).
2. DNS no Registro.br, tudo numa entrada só:
   - Site: apontar flashcardlg.com.br (e www) para a hospedagem escolhida; aguardar propagação e HTTPS ativo.
   - E-mail profissional: criar o encaminhamento contato@flashcardlg.com.br -> flashcardlg@gmail.com, para o aluno ver/usar o endereço profissional e a pergunta cair na caixa que Muse vigia a cada 10 minutos. Opção gratuita: Cloudflare Email Routing (exige trocar os nameservers do domínio para a Cloudflare no Registro.br e verificar o destino flashcardlg@gmail.com pelo link de confirmação); alternativa: MX/forwarding equivalente conforme a hospedagem/DNS escolhida. Sem esse encaminhamento, contato@flashcardlg.com.br não recebe mensagens.
3. Conferir no endereço novo: página principal, vídeo, página do concurso e os 6 botões de compra.
4. Google Search Console: validar a propriedade flashcardlg.com.br (TXT no Registro.br) e enviar https://flashcardlg.com.br/sitemap.xml.
5. Só então trocar a divulgação do link curto para o domínio.

Nada foi publicado, nenhum repositório criado, nenhum DNS alterado.
