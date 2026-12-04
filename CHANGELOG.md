# Changelog

## [101.7.8](https://github.com/risscsolutions/printformer-magento-2/compare/v101.7.5...v101.7.8) (2026-12-04)


### Bug Fixes

* **security:** fix stored XSS and sensitive data exposure in admin history log
* **security:** enable TLS certificate verification for outbound API requests
* **security:** add missing ACL checks for customer group rights
* **security:** require authentication for Printformer callback endpoints
* **security:** add ownership check for draft deletion and PDF download
* **security:** fix SQL injection in product relation update

## [101.7.5](https://github.com/risscsolutions/printformer-magento-2/compare/v101.7.3...v101.7.5) (2026-11-16)


### Bug Fixes

* **security:** fix SQL injection in cart configure preselection (product_id)
* **security:** fix SQL injection in draft deletion (selected_product_draft_id)

## [101.7.3](https://github.com/risscsolutions/printformer-magento-2/compare/v101.7.2...v101.7.3) (2025-02-27)


### Bug Fixes

* **WEM-2472:** deactivating the module now also deactivates the plugin. ([87cc373](https://github.com/risscsolutions/printformer-magento-2/commit/87cc373d040c7b0c407aea92963ae50ed6439cd2))

## [101.7.2](https://github.com/risscsolutions/printformer-magento-2/compare/v101.7.1...v101.7.2) (2025-02-27)


### Features

* **WEM-2460:** added Printformer user groups ([04417f7](https://github.com/risscsolutions/printformer-magento-2/commit/04417f71852599d61712d967e62efb8f4910744b))

## [101.7.1](https://github.com/risscsolutions/printformer-magento-2/compare/v101.7.0...v101.7.1) (2025-02-13)


### Bug Fixes

* **WEM-2479:** deleted jquery/ui ([4b4167d](https://github.com/risscsolutions/printformer-magento-2/commit/4b4167d5b959c56942d37bb46163548fa0c46008))
* **WEM-2478:** Ensured callback state processed is not overwritten. ([ca52f57](https://github.com/risscsolutions/printformer-magento-2/commit/ca52f57db69a4d6827fee3290e1450ae265a66ef))

## [101.7.0](https://github.com/risscsolutions/printformer-magento-2/compare/v101.6.1...v101.7.0) (2024-04-04)


### Features

* **WEM-2259:** generate api feed name in admin panel for product ([dbf3a56](https://github.com/risscsolutions/printformer-magento-2/commit/dbf3a567f99379c58e90da319636f85c5d249dc3))
* **WEM-2259:** generate css styles for feed attributes admin panel ([e7d7d21](https://github.com/risscsolutions/printformer-magento-2/commit/e7d7d21bc1ec4934b0ed14028f0430b45a5c6f50))
* **WEM-2402:** create unique draft session for designs in different tabs ([7b39a01](https://github.com/risscsolutions/printformer-magento-2/commit/7b39a011d96dca441fc83aa48a3bf869434a341e))


### Bug Fixes

* **WEM-2259:** change composer version ([7a25a3c](https://github.com/risscsolutions/printformer-magento-2/commit/7a25a3c8a6cf620fcf66b46cfb5a2337aa3bf10f))
* **WEM-2259:** fix param attribute in setup patch script ([6239694](https://github.com/risscsolutions/printformer-magento-2/commit/6239694965a12ce188ddd55f5ffb4f5727738309))
* **WEM-2402:** clean session draft after add to cart ([677d10f](https://github.com/risscsolutions/printformer-magento-2/commit/677d10fe4a8a099df0cab7229827ce1b42337a3c))
* **WEM-2406:** update composer version ([85bf1f7](https://github.com/risscsolutions/printformer-magento-2/commit/85bf1f77e7aa2fc01fc9f869e1d51d7b1694fbef))

## [101.6.1](https://github.com/risscsolutions/printformer-magento-2/compare/v101.6.0...v101.6.1) (2023-11-29)


### Bug Fixes

* **WEM-2280:** update version ([3803573](https://github.com/risscsolutions/printformer-magento-2/commit/3803573c828f0867366ee3e62c299d29960820dd))

## [101.6.0](https://github.com/risscsolutions/printformer-magento-2/compare/v101.5.3...v101.6.0) (2023-11-29)


### Features

* **WEM-2349:** added MIT license file ([5dff841](https://github.com/risscsolutions/printformer-magento-2/commit/5dff8416ea7c6fcf51bb497a2233908bb4d3f71e))

## [101.5.3](https://github.com/risscsolutions/printformer-magento-2/compare/v101.5.2...v101.5.3) (2023-11-03)


### Bug Fixes

* **WEM-1880:** update composer version ([fd00952](https://github.com/risscsolutions/printformer-magento-2/commit/fd0095225ba91d0bbe3b8b89903d9f2be717f0a5))

## [101.5.2](https://github.com/risscsolutions/printformer-magento-2/compare/v101.5.1...v101.5.2) (2023-11-03)


### Bug Fixes

* **WEM-1816:** fixed draft product grid filtration by product name ([2719b7f](https://github.com/risscsolutions/printformer-magento-2/commit/2719b7fb19bc51105a2c246dd58be01496819ab2))

## [101.5.1](https://github.com/risscsolutions/printformer-magento-2/compare/v101.5.0...v101.5.1) (2023-09-01)


### Bug Fixes

* **WEM-2238:** fixed error undefined variable count for products without images ([8b59cd7](https://github.com/risscsolutions/printformer-magento-2/commit/8b59cd752fecccc4b1be26b2391c167692613b36))

## [101.5.0](https://github.com/risscsolutions/printformer-magento-2/compare/v101.4.0...v101.5.0) (2023-09-01)


### Features

* additional logic to load over setup-command ([2855f47](https://github.com/risscsolutions/printformer-magento-2/commit/2855f47085d19503634abcf718132ea59647b197))
* **wem-1845:** change complete extension logic from master-id to identifier ([ed3e284](https://github.com/risscsolutions/printformer-magento-2/commit/ed3e284fa7864fcc606694427fdc471e65291ce6))


### Bug Fixes

* avoid indexer creations in branch ([cf95825](https://github.com/risscsolutions/printformer-magento-2/commit/cf95825b05b0c280824fc0768320b1c4e2b26c58))
* **WEM-1816:** added identifier column printformer product grid instead of master id ([4aa3291](https://github.com/risscsolutions/printformer-magento-2/commit/4aa329117220faab714398c4e76d1939eb2afccc))

## [101.4.0](https://github.com/risscsolutions/printformer-magento-2/compare/v101.3.2...v101.4.0) (2023-06-16)


### Features

* **WEM-2159:** added each for product options and load values into custom attributes ([d8137bb](https://github.com/risscsolutions/printformer-magento-2/commit/d8137bb46a9bd2d205570bf8213d92af0afb6c20))

## [101.3.2](https://github.com/risscsolutions/printformer-magento-2/compare/v101.3.1...v101.3.2) (2023-06-16)


### Bug Fixes

* **WEM-2179:** resolve function getPdf() bug with missing property quoteId ([f5076eb](https://github.com/risscsolutions/printformer-magento-2/commit/f5076ebc0564de39bed859c71e86ed7eb6f1c847))

## [101.3.1](https://github.com/risscsolutions/printformer-magento-2/compare/v101.3.0...v101.3.1) (2023-05-12)


### Bug Fixes

* **WEM-2155:** get last draftId for file pdf links ([f210f2a](https://github.com/risscsolutions/printformer-magento-2/commit/f210f2ac44b1dc52e6fe4012c4ac17c979e14d37))
* **WEM-2155:** resolve store logic for admin print file links ([4e86dab](https://github.com/risscsolutions/printformer-magento-2/commit/4e86dab410b04e45c29c6ed95cdb4b54b2067583))

## [101.3.0](https://github.com/risscsolutions/printformer-magento-2/compare/v101.2.1...v101.3.0) (2023-05-05)


### Features

* **WEM-2127:** page wishlist edit add to cart removes item from wishlist ([466d172](https://github.com/risscsolutions/printformer-magento-2/commit/466d1720a24acc95592718024698e1d636e827dc))


### Bug Fixes

* **WEM-1861:** save value mandator name for default admin store ([d4ca678](https://github.com/risscsolutions/printformer-magento-2/commit/d4ca6789c9b6360d0613fbe3185eb770ccb76905))
* **WEM-2127:** delete wrong code wishlist ([63df29c](https://github.com/risscsolutions/printformer-magento-2/commit/63df29c98768963049e46a40de41db0dd49bbb2e))
* **WEM-2127:** unset session link wishlist ([e253a8b](https://github.com/risscsolutions/printformer-magento-2/commit/e253a8b9b69a6291ff0356206f5653a0434c8211))
* **wem-2128:** replaces customer save by customer save attribute and fixes header key ([06d72e8](https://github.com/risscsolutions/printformer-magento-2/commit/06d72e8ff3e9beb70d915affdd77bd56acdf7a77))

## [101.2.1](https://github.com/risscsolutions/printformer-magento-2/compare/v101.2.0...v101.2.1) (2023-03-22)


### Bug Fixes

* check variable for type data-object ([ae3b037](https://github.com/risscsolutions/printformer-magento-2/commit/ae3b0375c9af3555308b70d1f69ec6621130c084))
* fix variable-error for quote-model on handling add-to-cart from category page ([1d561b6](https://github.com/risscsolutions/printformer-magento-2/commit/1d561b674d7225b12f09178f1c39177271e12bbb))
* fix(WEM-2048): fix issue with "Add to cart" button on category page ([1c8d1b30](https://github.com/risscsolutions/printformer-magento-2/commit/1c8d1b30))

## [101.2.0](https://github.com/risscsolutions/printformer-magento-2/compare/v101.1.0...v101.2.0) (2023-03-17)


### Features

* **WEM-2089:** add new property social for SocialMedia module ([725e5ed](https://github.com/risscsolutions/printformer-magento-2/commit/725e5ed8cb6fc0a5c0c48234f671b2fdb9e3137e))

## [101.1.0](https://github.com/risscsolutions/printformer-magento-2/compare/v101.0.1...v101.1.0) (2023-03-17)


### Features

* **WEM-2099:** added helper for db-operations as for example store-id-research ([af42ffd](https://github.com/risscsolutions/printformer-magento-2/commit/af42ffd286a7ab27bb9a21f89ce8acf674599c6f))

## [101.0.1](https://github.com/risscsolutions/printformer-magento-2/compare/v101.0.0...v101.0.1) (2023-02-24)


### Bug Fixes

* **WEM-2046:** fix undefined class method uploadPdf() ([efe3b84](https://github.com/risscsolutions/printformer-magento-2/commit/efe3b8432b6c5bbe80a8e42a77efdcac7f1a76e9))


### Miscellaneous Chores

* increase max body length in commitlint.config.js ([7c40e17](https://github.com/risscsolutions/printformer-magento-2/commit/7c40e1760006acd5e1075dc30640639bc61b2a2b))

## [101.0.0](https://github.com/risscsolutions/printformer-magento-2/compare/100.9.5...v101.0.0) (2023-01-26)


### ⚠ BREAKING CHANGES

* **WEM-2007:** Releases will receive a new version history

### Features

* **WEM-2007:** add git workflow files ([50386f3](https://github.com/risscsolutions/printformer-magento-2/commit/50386f39227868890c7419ecaf99941ceba00a6f))
