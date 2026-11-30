# Landing page do e-book Adventus

Site estático. Rodar: `python3 -m http.server 8080` e abrir http://localhost:8080.

- Link de compra: todos os botões têm o atributo `data-comprar`. Troque o `href` deles (hoje abrem o WhatsApp) e o texto "O botão abre uma conversa no WhatsApp".
- Endereço: https://lp.doceolatim.com.br/ (hospedagem Hostinger; DNS na Cloudflare). Se mudar, atualize `index.html`, `sitemap.xml` e `robots.txt`.
- `robots.txt` e `sitemap.xml` vão na raiz do subdomínio.
- Depois do Advento, revisar a faixa de prazo, a pergunta "ainda dá tempo" (também no JSON-LD) e o rótulo "Advento 2026".
