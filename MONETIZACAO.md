# Monetização — passo a passo (custo zero)

Tudo abaixo tem plano gratuito. A plataforma fica com uma taxa só quando você vende algo; não há mensalidade.
Depois de criar cada conta, cole o link no objeto `CONFIG` no fim do `index.html`. Botão com campo vazio fica escondido.

| # | O quê | Onde (grátis) | Campo no CONFIG |
|---|---|---|---|
| 1 | Email de contato/vendas | Crie um Gmail da marca (ex.: latehoursfocus@…) | `email` |
| 2 | Gorjetas | ko-fi.com (0% de taxa em doações) | `tip` |
| 3 | Membership "night shift" ($4/mês) | Ko-fi → Memberships (taxa de 5% no plano grátis) | `membership` |
| 4 | Licença mensal ($9) e faixa avulsa ($19) | Ko-fi Shop ou Gumroad (só taxa por venda) | `licenseMonthly`, `licenseTrack` |
| 5 | Merch | fourthwall.com ou Spring: produção sob demanda, sem estoque | `merch` |
| 6 | Newsletter | buttondown.com (grátis até 100 inscritos) | `newsletter` (seu usuário) |
| 7 | Spotify / Apple Music | RouteNote, plano free (fica com 15%). DistroKid é pago, evite. | `spotify`, `appleMusic` |
| 8 | Instagram / TikTok | Perfis da marca. Poste cortes de 30s dos mixes com link do canal. | `instagram`, `tiktok` |

## YouTube
- **AdSense / Programa de Parcerias:** 1.000 inscritos + 4.000 h de exibição (ou 10 M de views de Shorts). Mixes longos acumulam horas rápido.
- Ao entrar no programa: ative **Memberships** e troque `membership` por `https://www.youtube.com/@LateHoursFocus/join`.
- **Shopping:** ligue a loja Fourthwall ao canal para a merch aparecer embaixo dos vídeos.
- Ponha o link do site na descrição e no comentário fixado de todo vídeo.

## Licenças (a maior fonte de receita)
- Os termos estão em `license.html`.
- Quem comprar manda o link do canal e você libera (whitelist) o canal. Se a música estiver no Content ID via RouteNote, faça isso pelo painel deles. Se não estiver, não tem claim nenhum.
- Entregue os arquivos (WAV/stems) pelo próprio Ko-fi/Gumroad ou por link do Google Drive.

## Hospedagem
GitHub Pages é grátis: Settings → Pages → branch `main`. Domínio próprio é opcional e pago.
