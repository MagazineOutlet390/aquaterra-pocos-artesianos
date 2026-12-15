# AQUATERRA — Poços Artesianos | demonstração comercial

Site estático, autocontido em index.html (HTML/CSS/JS/SVG). Sem dependências, sem build, sem bibliotecas externas. As ilustrações vetoriais são originais e conceituais; não representam obras ou equipamentos de Edinho. Não há vídeo real. O nome Aquaterra é provisório, não verificado quanto a disponibilidade marcária.

## Prévia
Abra index.html em um navegador moderno. A navegação, animações e formulário são locais. O WhatsApp exige conexão e confirmação de envio pelo visitante.

## Contato e dados
Número provisório transcrito da placa: +55 19 98456-6118. Confirme a leitura e titularidade antes da apresentação/publicação. A constante CONFIG no fim do HTML centraliza o número usado por JavaScript. Atualize também os hrefs wa.me e o número visível, que funcionam sem JS. Não há endereço, depoimentos, clientes, certificações, resultados ou serviços complementares confirmados. Não há rastreamento ou backend. O formulário apenas abre uma mensagem WhatsApp.

## Publicação de demonstração — Cloudflare Pages
- Crie um projeto separado e use Direct Upload com os arquivos da pasta (ou repositório GitHub separado, branch main).
- Framework preset: None. Build command: vazio. Output directory: raiz (`.`), caso a integração solicite.
- Não crie regras de fallback SPA nem `_redirects`. `404.html` permite resposta 404 real em Pages; valide externamente após o deploy.
- `_headers` adiciona X-Robots-Tag noindex e cabeçalhos básicos. `robots.txt` bloqueia crawling de demonstração; noindex no HTML e cabeçalho são defesa adicional, não controle de acesso. Para demonstração privada, use Cloudflare Access ou outra autenticação; não compartilhe link público sem necessidade.
- Se utilizar Workers Static Assets, configure a pasta de assets e `not_found_handling: 404-page`, sem SPA fallback; valide cabeçalhos e rotas no Worker. Não reutilize um Worker ou projeto existente de cliente.

## Antes de lançar oficialmente
Confirmar marca, contato, autorização de uso, serviços, área atendida, dados empresariais, responsável técnico quando aplicável, fotos/vídeo reais e informações legais. Atualizar título/descrição, canonical absoluta, Open Graph com imagem pública, favicon, sitemap com URLs absolutas e robots; retirar noindex apenas após autorização, validação do conteúdo e deployment. Configurar GSC e GA4 se autorizado, sem transmitir PII. Testar HTTPS, 200/404, HTML inicial, mobile, acessibilidade, Core Web Vitals, botões, consentimento e eventos. A demo não afirma possuir credenciais, garantias de água, vazão ou instalações realizadas.


## Assets visuais incluídos

- `assets/hero-perfuracao.mp4` — vídeo do hero
- `assets/chacara-sitio.webp` — card Chácaras e sítios
- `assets/agronegocio.jpg` — card Agronegócio
- `assets/industrias.webp` — card Indústrias
- `assets/condominios.webp` — card Condomínios
