# Página repnovo.com.br — como mexer

- `index.html`: a página inteira (HTML + CSS + JS, sem bibliotecas).
- `anim/`: vídeos leves (480x270) e pôsteres das animações; carregam só quando aparecem na tela.
- `termos.html`, `privacidade.html`: rascunhos baseados no que o programa realmente faz. Revise antes de publicar.
- `sitemap.xml`, `robots.txt`: SEO.

## Vídeo de demonstração (45 a 60 s)
1. Grave o vídeo e salve `demo.mp4` (H.264, até ~8 MB) e `demo.jpg` (quadro de capa) nesta pasta.
2. Em `index.html`, procure `var DEMO = false;` e troque para `true`.
A seção "Veja como é simples produzir com o Repnovo" aparece sozinha.

## Eventos de análise
A página empilha eventos em `window.dataLayer` (page_view, hero_cta_click, download_click, animation_preview,
pricing_view, calculator_interaction, pro_cta_click, checkout_start, demo_video_play, demo_video_complete).
Nenhum script de terceiros foi adicionado: para medir, instale o Google Tag Manager ou o Pixel lendo o `dataLayer`.
Dependem do programa/servidor (a integrar depois): download_success, signup, trial_started, first_export, subscription_activated, purchase.

## Preço
Preços, link de checkout (https://pay.kiwify.com.br/fM0FFeD) e link de download foram mantidos como estavam.
Quando acabar a oferta de lançamento, troque R$ 49,90 / R$ 99,90 no bloco "planos", no simulador (`49.9` no script) e no JSON-LD.
