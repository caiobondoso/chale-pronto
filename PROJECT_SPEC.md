# PROJECT_SPEC.md — Chalé Pronto

> Página de vendas do Chalé Pronto, adaptada da matriz reutilizável em 2026-12-19.
> Oferta de referência: `~/workspace/chales/oferta-modelada-chales.md`.

## Identificação
- Nome do projeto: Chalé Pronto
- Nome do produto: Chalé Pronto — Pack de Projetos de Chalés de Baixo Custo
- Slug: chale-pronto
- Nicho: projetos de chalés (A-frame, alpino, rústico, moderno/compacto) para moradia, descanso ou Airbnb
- Objetivo: vender o pack de projetos com plantas e medidas em PDF pelo Facebook
- Domínio/subdomínio: não configurado (definir ao publicar)

## Stack
- Framework: React + Vite + TypeScript + Tailwind (matriz)
- Build: `pnpm predeploy` (Node 22.16.0 e pnpm 10.26.0 no painel, conforme README)
- Output: `dist/`
- GitHub: repositório ainda não criado (subir esta pasta quando o Caio autorizar)
- Cloudflare Pages: `wrangler.jsonc` com name `chale-pronto` e `pages_build_output_dir: ./dist`

## Identidade variável
- brand-primary: `#1d4a36` (verde-pinheiro)
- brand-primary-dark: `#123324`
- brand-primary-light: `#2e6b4e`
- cta-color: `#7d4f0c` (madeira/dourado)
- cta-dark: `#5d3a07`
- cta-light: `#9c6a1e`
- Logo: não informado (nome está no mockup da Hero)
- Favicon: não informado

## Barra de urgência
- Ativa: sim
- Texto: "Oferta de lançamento — preço válido hoje" + data local do visitante (`pt-BR`)
- Confirmar com o Caio se o preço de lançamento vale só no dia; se não, trocar o texto ou desativar.

## Hero
- Imagem: `/images/hero-chale-pronto.webp` (1200×800, crop do mockup)
- Alt: Mockup do Chalé Pronto com chalés de madeira, plantas baixas e medidas prontas
- H1: +150 Projetos de Chalés Lindos e Baratos pra Construir Sem Gastar uma Fortuna
- Parágrafo: Modelos A-frame, alpinos, rústicos e modernos com plantas e medidas em PDF, prontos pra você tirar o chalé do papel — pra morar, descansar ou alugar no Airbnb. Acesso vitalício e pagamento no Pix.
- CTA: QUERO OS PROJETOS AGORA! (rolagem para a seção de ofertas)
- Selo: `/images/selos-seguranca-compra.svg`

## Resultados (modelos, sem prova social)
- Título: Veja alguns modelos que você encontra no pack
- 6 imagens 2:3 (800×1200) de modelos ilustrativos: A-frame, alpino, rústico, moderno, rústico à beira do lago e A-frame ao pôr do sol
- Sem depoimentos inventados; alt descritivo com "Modelo ilustrativo"

## Módulos (categorias)
### Categoria 01 — A-frame e alpinos
- Imagem: `/images/modulo-01-a-frame-alpino.webp` (900×900)
- Descrição: telhado alto, vidro e visual de chalé de montanha; plantas com medidas em PDF.
### Categoria 02 — Rústicos de madeira
- Imagem: `/images/modulo-02-rustico.webp` (900×900)
- Descrição: cabanas de madeira e pedra para fim de semana, descanso ou hospedagem.
### Categoria 03 — Modernos e compactos
- Imagem: `/images/modulo-03-moderno-compacto.webp` (900×900)
- Descrição: modelos atuais e enxutos para construir gastando pouco; moradia ou Airbnb.

## Bônus (só no Plano Completo)
### Bônus 01 — Elétrica e hidráulica
- Imagem: `/images/bonus-01-eletrica-hidraulica.webp` (crop do mockup, ilustrativo)
- Valor riscado: R$ 39,00 (confirmar com o Caio)
### Bônus 02 — Planilha de custos da obra
- Imagem: `/images/bonus-02-planilha-custos.webp` (crop do mockup, ilustrativo)
- Valor riscado: R$ 29,00 (confirmar com o Caio)
### Bônus 03 — Guia de materiais e fornecedores
- Imagem: `/images/bonus-03-guia-materiais.webp` (chalé alpino, ilustrativo)
- Valor riscado: R$ 29,00 (confirmar com o Caio)

## Plano Essencial
- Itens: 150 projetos selecionados; Modelos A-frame e alpinos; Plantas com medidas em PDF; Acesso vitalício
- Preço anterior: R$ 47,00
- Parcelas: 2x de R$ 9,95 (confirmar parcelamento real na Cakto)
- À vista no Pix: R$ 19,90
- CTA: QUERO O ESSENCIAL (abre o modal de upgrade)
- Checkout: VAZIO — TODO em `src/config/links.ts` (criar produto na Cakto)

## Plano Completo (Mais vendido)
- Itens: +250 projetos completos; Planta baixa e fachadas; +100 projetos exclusivos; os 3 bônus com valores riscados; Acesso vitalício
- Preço anterior: R$ 97,00
- Parcelas: 2x de R$ 14,95 (confirmar parcelamento real na Cakto)
- À vista no Pix: R$ 29,90
- CTA: QUERO O COMPLETO
- Checkout: VAZIO — TODO em `src/config/links.ts` (criar produto na Cakto)

## Modal de upgrade
- Abre pelo Plano Essencial; mensagem "Por só R$ 10 a mais" e lista vinda da mesma fonte do Plano Completo
- Preço do modal: igual ao Plano Completo (de R$ 97,00; 2x de R$ 14,95; R$ 29,90 no Pix) — sem desconto inventado
- Checkout upgrade: VAZIO — TODO em `src/config/links.ts` (apontar para o checkout do Completo)

## Garantia
- Prazo: 7 dias
- Título: 7 dias de garantia
- Texto: reembolso de 100% sem burocracia dentro do prazo

## FAQ
1. Os projetos servem pra construir de verdade? Sim, base completa com plantas e medidas; recomendamos engenheiro/arquiteto local para adaptar ao terreno e às normas da cidade.
2. Vem com medidas? Sim, planta baixa cotada e fachadas em cada projeto principal.
3. Como recebo? Acesso imediato por e-mail após o pagamento; acesso vitalício.
4. Serve pra Airbnb? Sim, modelos pensados para o hóspede fotografar e compartilhar.
5. E se eu não gostar? 7 dias de garantia, reembolso total sem burocracia.

## Rodapé
- Marca: Chalé Pronto
- Copyright: © 2026 Chalé Pronto + aviso de que os projetos são base de planejamento e a construção deve ter acompanhamento de engenheiro ou arquiteto local
- Privacidade/Termos/Suporte: não informados (links vazios)

## Assets
Todos em `public/images/`, WebP (qualidade 82) + os 3 SVGs protegidos da matriz.

| Uso | Arquivo | Tamanho | Proporção |
|---|---|---|---|
| Hero | hero-chale-pronto.webp | 1200×800 | 3:2 |
| Modelos 01–06 | modelo-0X-*.webp | 800×1200 | 2:3 |
| Categorias 01–03 | modulo-0X-*.webp | 900×900 | 1:1 |
| Bônus 01–03 | bonus-0X-*.webp | 900×900 | 1:1 |

Fontes: mockup e fotos de categoria em `~/workspace/imagine_media/` (geradas para o produto). Modelos 05 e 06 reutilizam as fotos rústica e A-frame com crops diferentes.

## Tracking
- Meta Pixel ID: VAZIO — criar pixel NOVO do Chalé Pronto e preencher `src/config/tracking.ts`
- Não reutilizar pixel de outro produto (kit de atividades, jogos cristãos, caixas natalinas)
- PageView carrega sozinho quando o ID for preenchido; UTMs/fbclid/gclid/ttclid são anexados aos checkouts automaticamente

## SEO
- Title: Chalé Pronto — +150 Projetos de Chalés com Plantas e Medidas
- Description: pack com +150 projetos, plantas e medidas em PDF, acesso vitalício a partir de R$ 19,90 no Pix
- Canonical/OG image: não informados (preencher com a URL pública ao publicar)
- Robots: `noindex,nofollow` (revisar ao publicar)

## Regras específicas
- Estrutura fixa da matriz; sem CTA depois do FAQ
- Sem depoimentos/provas inventadas; imagens de modelos são ilustrativas
- Não prometer além da oferta: entrega real dos PDFs/bônus precisa existir antes de anunciar
- Aviso de responsabilidade (engenheiro/arquiteto local) no FAQ e no rodapé

## Status
- [x] Spec preenchido com os dados do Chalé Pronto
- [x] Copy aplicada em `src/config/content.ts`
- [x] Assets WebP gerados e validados
- [x] Tema madeira/verde-pinheiro/dourado
- [x] Build local aprovado (`pnpm predeploy`, Node 24 local; painel usa Node 22.16.0)
- [ ] Checkouts da Cakto (Essencial, Completo e upgrade) em `src/config/links.ts`
- [ ] Pixel novo do produto em `src/config/tracking.ts`
- [ ] Confirmar valores riscados dos bônus e parcelamento na Cakto
- [ ] Confirmar texto da barra de urgência
- [ ] Entrega real pronta (PDFs por categoria + bônus) na Cakto
- [ ] Preview aprovado pelo Caio
- [ ] Repositório GitHub criado e push autorizado
- [ ] Publicação (Lovable/Cloudflare) autorizada
