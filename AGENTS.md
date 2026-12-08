# MageSuite_ProductsRenderer

## Overview

- Module: `MageSuite_ProductsRenderer`
- Namespace: `MageSuite\ProductsRenderer`
- Package: `creativestyle/magesuite-products-renderer`
- GitLab repo: `magesuite/products-renderer`
- Project: reusable MageSuite module
- Depends on:
  - `MageSuite_ContentConstructorFrontend` (not declared in `module.xml` nor `composer.json`): every endpoint renders its `Block\Component` of type `product-carousel` / `product-grid` and uses `ProductCarouselDataProvider::COLLECTION_TYPE_DATABASE`
  - `Magento_Catalog`: related/cross-sell/up-sell IDs and categories
- Config reader: `Helper/Configuration.php` (reads core `catalog/frontend/grid_per_page`; no own config)

## Summary

Provides frontend AJAX endpoints that return the HTML of a content-constructor product carousel or product grid as JSON (`{"content": ...}`), for product IDs or SKUs passed in the request or for the related, cross-sell or up-sell products of a given product. Used by the theme's minicart carousel, by the catalog product listing compatibility module (e.g. recently viewed widgets rendered as MageSuite carousels) and by project integrations such as Nosto recommendations. Products are loaded straight from the database instead of Elasticsearch, limited to the store's grid-per-page value.

## Features

### 1. Recommendation carousel endpoint

- Entry: `Controller/Recommendation/Carousel.php`, GET `products_renderer/recommendation/carousel` (`etc/frontend/routes.xml`)
- Logic:
  - params: `id` (passed as is to `product_ids`, array or scalar) and/or `skus[]` (array, imploded)
  - `limit` = `catalog/frontend/grid_per_page` of the store (PROS-267); the request cannot change it
- Gotchas:
  - caller: `magesuite-catalog-product-listing-compatibility` `listing-carousel-ext.js` (sends `id[]`); that module sequences this one
  - with `skus`, content-constructor's data provider returns right after the SKU filter: no stock filter, no limit

### 2. Recommendation grid endpoint (HAAR-2503)

- Why: render externally sourced recommendations (Nosto) as a product grid row in the category view
- Entry: `Controller/Recommendation/Grid.php`, GET `products_renderer/recommendation/grid`
- Logic:
  - params as the carousel plus `rows_desktop` (default `1`), `rows_tablet` (`2`), `rows_mobile` (`4`) and `limit`, capped by `grid_per_page`
- Gotchas:
  - no caller in `vendor/creativestyle`; used by project code

### 3. Related products carousel endpoint

- Entry: `Controller/Related/Carousel.php`, GET `products_renderer/related/carousel`; `Service/RelatedProductsResolver.php`, `Service/ProductCategoryResolver.php`
- Logic:
  - params: `id` (cast to int) and `relation_type` = `related` | `crosssell` | `upsell`
  - no related products → `{"content": "", "category": []}` without rendering (NKD-3471: an empty ID list used to render all products)
  - response also carries `category` {`url`, `name`} of the first active, non-root category of the first related product
- Gotchas:
  - caller: theme-creativeshop `minicart-offcanvas.ts` (`products_carousel.relation_type` from `view.xml`)

### 4. Database collection instead of Elasticsearch (HAAR-2953)

- Why: loading the carousel collection triggered an unnecessary Elasticsearch request
- Logic:
  - all three endpoints pass `collection_type = database`; removing it switches content-constructor back to the Elasticsearch collection

## Known inaccuracies

- `etc/changelog.xml` lists only version 2.2.2; `composer.json` still requires `php >=5.6`
- `etc/module.xml` uses a relative XSD path and has no `<sequence>`
- `Recommendation/Carousel` and `Grid` call `implode()` on `skus`, so a scalar `skus` parameter causes a fatal `TypeError`; request params are passed to the component unvalidated
- README only links to the Confluence page

## Tests

- None
