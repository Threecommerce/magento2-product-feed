# Changelog

Tutte le modifiche rilevanti a questo modulo sono documentate in questo file.

Il formato è basato su [Keep a Changelog](https://keepachangelog.com/it/1.1.0/)
e questo progetto aderisce al [Semantic Versioning](https://semver.org/lang/it/).

## [1.3.0] - 2026-12-16

### Added
- **Recensioni dei clienti Google**: invito al sondaggio (survey opt-in) sulla pagina di conferma ordine, sia del checkout
  Magento sia del One Step Checkout, in JavaScript puro (Luma, Breeze, Hyvä) e con nonce CSP. Opzioni: ID Merchant
  Center, giorni lavorativi di consegna stimata, posizione dell'invito. I GTIN dei prodotti arrivano dall'attributo GTIN
  del feed. Spento di default.

## [1.2.0] - 2026-12-15

### Added
- Opzione admin «Escludi le categorie (ID)»: i prodotti assegnati a queste categorie o alle loro sottocategorie
  non entrano nel feed (es. una categoria interna di prodotti in revisione).

## [1.1.1] - 2026-12-04

### Fixed
- `g:product_type` usa solo categorie attive della radice della store view: le categorie disabilitate (o sotto una
  categoria disabilitata) e quelle di altri alberi non compaiono più nel feed.

## [1.1.0] - 2026-11-08

### Added
- Opzione admin «Includi i prodotti con prezzo 0» (default No): i prodotti gratuiti prima erano sempre esclusi.

## [1.0.0] - 2026-11-05

### Added
- Feed XML (RSS 2.0 con namespace `g:`) per **Google Merchant Center** e per il **catalogo Meta** (Facebook e Instagram),
  un file per profilo e per store view, in `pub/media/threecommerce_productfeed/`.
- URL con token non indovinabile, derivato dalla chiave di cifratura (stabile nel tempo).
- Generazione da cron (controllo orario, rigenera i file più vecchi di N ore) e dal comando
  `bin/magento threecommerce:productfeed:generate [--store=] [--profile=google|meta]`; il file viene scritto
  su un temporaneo e rinominato a fine lavoro.
- Prezzi dall'indice (speciali, date e regole catalogo già applicati), con IVA come nel negozio;
  `price` + `sale_price` quando c'è uno sconto.
- Filtri: tipi di prodotto, categorie, esclusione per attributo, prodotti esauriti.
- Dati: marca, GTIN, MPN (o SKU), categoria Google, immagini aggiuntive, `product_type` dal percorso categoria,
  `identifier_exists = no` per Google quando mancano GTIN e MPN.
- Configurazione in *Negozi → Configurazione → Threecommerce Plugins → Product Feed*, con gli URL dei feed e lo stato.
