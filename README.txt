
PARA PUBLICAR E USAR O QR CODE

1) Publique a pasta 'site-poluicao-marinha' em um serviço gratuito (GitHub Pages, Netlify, Vercel) ou no servidor/Google Drive da escola.
2) Copie a URL pública da página 'index.html'.

QR CODE:
- O arquivo 'qr-code.png' aponta para: https://example.com/poluicao-marinha
- Para atualizar o QR com sua URL final, você pode:
  a) Usar um gerador online e substituir 'qr-code.png' pelo novo arquivo.
  b) Se souber Python, rode:

      import qrcode
      img = qrcode.make("SUA_URL_AQUI")
      img.save("qr-code.png")

3) Imprima o QR code e coloque no pôster do projeto. Ao escanear, a página abrirá imediatamente.

Observação: todos os recursos são locais (sem internet). As fontes são do sistema e as imagens estão em assets/images.
