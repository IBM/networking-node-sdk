# [0.44.0](https://github.com/IBM/networking-node-sdk/compare/v0.43.0...v0.44.0) (2026-12-16)


### Bug Fixes

* **deps:** update dependency node to v26 - [#372](https://github.com/IBM/networking-node-sdk/issues/372)⁠ ([32ec8a0](https://github.com/IBM/networking-node-sdk/commit/32ec8a01048263cb4b4257cb979ca0a55dadce80))
* **deps:** upgrade upstream dev deps ([6778bd2](https://github.com/IBM/networking-node-sdk/commit/6778bd2d12c04eafe478646d9bab7ea4a91d8d5a))


### Features

* **dnssvcsv1:** add clear custom resolver cache feature ([b7ab239](https://github.com/IBM/networking-node-sdk/commit/b7ab239d4cd36b3aa046aced0165c923393afa90))

# [0.43.0](https://github.com/IBM/networking-node-sdk/compare/v0.42.3...v0.43.0) (2026-10-27)


### Features

* **transitgateway:** add drsaas to tgw ([#367](https://github.com/IBM/networking-node-sdk/issues/367)) ([67cb306](https://github.com/IBM/networking-node-sdk/commit/67cb3068eac1f7a399b2dd0f1db81c4e7f11b0bc))

## [0.42.3](https://github.com/IBM/networking-node-sdk/compare/v0.42.2...v0.42.3) (2026-10-27)


### Bug Fixes

* **ci:** add detect secrets to the workflow ([c47ee37](https://github.com/IBM/networking-node-sdk/commit/c47ee37d98698bdf1a33cf7dd5e75e18c7862d99))
* detect secrets audit fixes ([4f35604](https://github.com/IBM/networking-node-sdk/commit/4f35604db2147095f2591ac87c98358f9e69a7a9))
* **package:** audit fix upgrade ([f98c37d](https://github.com/IBM/networking-node-sdk/commit/f98c37d884cee457e82cbfb4031976222062945e))

## [0.42.2](https://github.com/IBM/networking-node-sdk/compare/v0.42.1...v0.42.2) (2026-10-22)


### Bug Fixes

* **package:** remove files which is unnecessary for npx semantic release ([1f8b946](https://github.com/IBM/networking-node-sdk/commit/1f8b946e2f48b8bc160631182730b47e930c476b))
* **security:** exclude credential and dev-only files from npm package via .npmignore ([0c8315e](https://github.com/IBM/networking-node-sdk/commit/0c8315e34107c130eb571cdcfe606b8cec8235f5))

## [0.42.1](https://github.com/IBM/networking-node-sdk/compare/v0.42.0...v0.42.1) (2026-10-20)


### Bug Fixes

* pass the package details on the slack notification ([3d223e9](https://github.com/IBM/networking-node-sdk/commit/3d223e98eb903a6e3f8ec8bbf9fcde255b97bcac))
* resolve readme render on package page ([20d9810](https://github.com/IBM/networking-node-sdk/commit/20d9810533313a40bbc4f0e01db6065d801f10ea))
* updated prequests node version text ([1220b22](https://github.com/IBM/networking-node-sdk/commit/1220b225a57c2e1226cc69fa244d833e7af42027))

# [0.42.0](https://github.com/IBM/networking-node-sdk/compare/v0.41.0...v0.42.0) (2026-10-20)


### Bug Fixes

* **CIS:** added additional scenarios for gateway operations and fixed label response handling ([fe1f005](https://github.com/IBM/networking-node-sdk/commit/fe1f005bf6b2fd4b88182094f72ccd5e5c04671d))
* **cis:** update ai security for apps to latest specs ([277a48a](https://github.com/IBM/networking-node-sdk/commit/277a48a6bff1d5d9d75792a70433615f8256c198))
* **cis:** update ai security to latest spec ([e0c2436](https://github.com/IBM/networking-node-sdk/commit/e0c24360fd7d9d7112ec0e99a82cd7b46dd0f084))
* **CIS:** update AI Security with latest specs ([ef7545c](https://github.com/IBM/networking-node-sdk/commit/ef7545c122b40b3f9a9e96aab61317d52254afb6))
* npm pkg fix and few adjustments ([9542b3f](https://github.com/IBM/networking-node-sdk/commit/9542b3fc4cce5708cdde374d3aef89f08b9359e9))
* semantic release failure on fetch github node repo ([f9a2527](https://github.com/IBM/networking-node-sdk/commit/f9a252771fdd0daa1c72e5f02b1fabaa37f86504))


### Features

* **CIS:** Add Support for AI Security for Apps ([9e9ae49](https://github.com/IBM/networking-node-sdk/commit/9e9ae49d6f010dcb3f1b8f0fc7ee61f684a3709a))

# [0.41.0](https://github.com/IBM/networking-node-sdk/compare/v0.40.0...v0.41.0) (2026-10-18)


### Bug Fixes

* axios vuln via ibm-cloud-sdk-core ([6427c9f](https://github.com/IBM/networking-node-sdk/commit/6427c9faf11d81c93d8c6bc6c42e1ce0a9eaaa76))
* **CI:** added github actions ([448cfcd](https://github.com/IBM/networking-node-sdk/commit/448cfcd38f9090e9ff14975993a795b5894e55a3))
* **CI:** changed registry ref in package lock ([d7be844](https://github.com/IBM/networking-node-sdk/commit/d7be844ebbbd12825e2347ed17ef715d4323ad53))
* **CI:** ignore scripts during semantic release ([9cd7b49](https://github.com/IBM/networking-node-sdk/commit/9cd7b4901be979a809df72b1d577174786e482cd))
* **ci:** migrate from Travis CI to GitHub Actions and align release flow with other sdks ([e3fdf92](https://github.com/IBM/networking-node-sdk/commit/e3fdf926a1c018a676cc7db0c04967fb3b01b419))
* **cis:** lint changes post upgrade ([f6a48de](https://github.com/IBM/networking-node-sdk/commit/f6a48defb9fb74469f57976c777060c48f4a2ecf))
* **deps:** semantic-release upgrade and other overrides ([bf6d35d](https://github.com/IBM/networking-node-sdk/commit/bf6d35d3db67fc7b9e47e115ad42c77f8cf57e6c))
* **deps:** ts lint configuration ([2bf9e02](https://github.com/IBM/networking-node-sdk/commit/2bf9e02f80e3d75d11eb7810aabd95f2c48c95ad))
* **deps:** update dependency @types/node to v24 ([ddf9c77](https://github.com/IBM/networking-node-sdk/commit/ddf9c775f055525f15020dd248735f7f520ce6ba))
* **lint:** upgrade changes in eslint and tslint ([4217140](https://github.com/IBM/networking-node-sdk/commit/421714098e524a6cbb5c6d4c2eabe1c4df9ae431))
* naming inconsistencies in integration test files ([#315](https://github.com/IBM/networking-node-sdk/issues/315)) ([82b29e3](https://github.com/IBM/networking-node-sdk/commit/82b29e3faa24f20afcd6e1117b5bae2a03121a6c))
* **npm-deps:** na artifactory to npm registry fixes ([cb5a389](https://github.com/IBM/networking-node-sdk/commit/cb5a389c8b322966ad2f73ec61d34a65b9fddc01))
* **npm-deps:** npm audit fixes ([8672339](https://github.com/IBM/networking-node-sdk/commit/86723391ecea7d713e48b94fc5db3d3cf2029a46))
* resolve npm vulnerability ([f39bca6](https://github.com/IBM/networking-node-sdk/commit/f39bca65852f610b1d9a1603841f919f93e56155))


### Features

* Add batch DNS records ([#313](https://github.com/IBM/networking-node-sdk/issues/313)) ([f053ee5](https://github.com/IBM/networking-node-sdk/commit/f053ee569ce8c2f240b07bf729052842645a62ef))
* Add security level settings operations ([#316](https://github.com/IBM/networking-node-sdk/issues/316)) ([e7158cc](https://github.com/IBM/networking-node-sdk/commit/e7158ccd987c86a5a44473493c4c48baaaf87eb0))
* Added Redundant Global TGW related changes ([7e04468](https://github.com/IBM/networking-node-sdk/commit/7e0446843cb216511893aae202eb12c594c7be4f))
* Added Redundant Global TGW related changes ([17ae79b](https://github.com/IBM/networking-node-sdk/commit/17ae79b3d1788eaf43c4c9d76a64e5cf73c01d85))
* Added Redundant Global TGW related changes ([2493bd5](https://github.com/IBM/networking-node-sdk/commit/2493bd5331f0f2d37847ecea26295457ff8a75ff))
* Added Redundant Global TGW related changes ([fc0bfff](https://github.com/IBM/networking-node-sdk/commit/fc0bffff3432a63b37ced90ab1e3cc4e55a24035))
* Added RG ID changes ([f826fb8](https://github.com/IBM/networking-node-sdk/commit/f826fb8ac4f940c49d5ca2819f67c40d7f30a0a2))
* Added RG ID changes ([ed4fc34](https://github.com/IBM/networking-node-sdk/commit/ed4fc3401d476bc4c5fc96d4155e41f755514e67))
* **cis/zone-settings:** updated with latest specs for zone settings ([#311](https://github.com/IBM/networking-node-sdk/issues/311)) ([9a3e185](https://github.com/IBM/networking-node-sdk/commit/9a3e18514fe1b4f0b179d5238e02e42ca464030b))
* **directlink:** add Secrets Manager support for authentication_key ([#310](https://github.com/IBM/networking-node-sdk/issues/310)) ([1fdbfe5](https://github.com/IBM/networking-node-sdk/commit/1fdbfe5be4ba27d9fe856c671d153d43a10e3c13))
* **logpush:** regenerate SDK and add comprehensive integration tests ([4d7f36a](https://github.com/IBM/networking-node-sdk/commit/4d7f36a5b01fd6a7fd41d6b069e0488a2c80b4aa))
* Update CIS SDK — CIS_Frontend_API_Spec-Lists ([#317](https://github.com/IBM/networking-node-sdk/issues/317)) ([15b6d58](https://github.com/IBM/networking-node-sdk/commit/15b6d582bb02ec682460acc47f6b143bff33ce93))

# [0.40.0](https://github.com/IBM/networking-node-sdk/compare/v0.39.1...v0.40.0) (2025-11-07)


### Bug Fixes

* updated with latest spec for tgw ([8bab838](https://github.com/IBM/networking-node-sdk/commit/8bab83893c55152d6175019ca3cf4d46f9d17e41))


### Features

* transit-gateway vpnaas changes ([1c62a97](https://github.com/IBM/networking-node-sdk/commit/1c62a971e1dd23d6d8c9cd87fe438cd456b40330))

## [0.39.1](https://github.com/IBM/networking-node-sdk/compare/v0.39.0...v0.39.1) (2025-10-16)


### Reverts

* Revert "feat: Introduced prefix-filters for GRE connections ([#280](https://github.com/IBM/networking-node-sdk/issues/280))" ([#288](https://github.com/IBM/networking-node-sdk/issues/288)) ([3678397](https://github.com/IBM/networking-node-sdk/commit/3678397a06e3b7b817ffa34be6db6e95f76f5574))

# [0.39.0](https://github.com/IBM/networking-node-sdk/compare/v0.38.1...v0.39.0) (2025-10-13)


### Features

* Introduced prefix-filters for GRE connections ([#280](https://github.com/IBM/networking-node-sdk/issues/280)) ([203b0ec](https://github.com/IBM/networking-node-sdk/commit/203b0ecde1a914f9f351d32b21ed552d5bee02f3))

## [0.38.1](https://github.com/IBM/networking-node-sdk/compare/v0.38.0...v0.38.1) (2025-09-05)


### Bug Fixes

* **deps:** update dependency @types/node to v22.18.1 ([#255](https://github.com/IBM/networking-node-sdk/issues/255)) ([ac7868c](https://github.com/IBM/networking-node-sdk/commit/ac7868cf11c9401c15cccbc5445f7144d5e254f3))

# [0.38.0](https://github.com/IBM/networking-node-sdk/compare/v0.37.0...v0.38.0) (2025-09-03)


### Features

* add ruleset to modules ([#261](https://github.com/IBM/networking-node-sdk/issues/261)) ([6cd1258](https://github.com/IBM/networking-node-sdk/commit/6cd12582798428e277a98ef9b4a5771b0ae39d5e))

# [0.37.0](https://github.com/IBM/networking-node-sdk/compare/v0.36.5...v0.37.0) (2025-08-27)


### Features

* rename allow_gre_traffic_across_zones ([#170](https://github.com/IBM/networking-node-sdk/issues/170)) ([fb4ba5b](https://github.com/IBM/networking-node-sdk/commit/fb4ba5b0437d6333c5062743ab4333b710d5e7a1))

## [0.36.5](https://github.com/IBM/networking-node-sdk/compare/v0.36.4...v0.36.5) (2025-08-14)


### Bug Fixes

* **deps:** update dependency @types/node to v22.17.1 ([#251](https://github.com/IBM/networking-node-sdk/issues/251)) ([fdb662e](https://github.com/IBM/networking-node-sdk/commit/fdb662e0c801e58d8d9d6c32371c10cf633852d7))

## [0.36.4](https://github.com/IBM/networking-node-sdk/compare/v0.36.3...v0.36.4) (2025-08-04)


### Bug Fixes

* **deps:** update dependency @types/node to v22.17.0 ([#243](https://github.com/IBM/networking-node-sdk/issues/243)) ([c27a538](https://github.com/IBM/networking-node-sdk/commit/c27a5382aa4262d795edf9a53365da67498dd170))

## [0.36.3](https://github.com/IBM/networking-node-sdk/compare/v0.36.2...v0.36.3) (2025-07-28)


### Bug Fixes

* **deps:** update dependency @types/node to v22.16.5 ([#231](https://github.com/IBM/networking-node-sdk/issues/231)) ([f11aa67](https://github.com/IBM/networking-node-sdk/commit/f11aa67e5be4488ef38f1c3b694584eabf11e729))

## [0.36.2](https://github.com/IBM/networking-node-sdk/compare/v0.36.1...v0.36.2) (2025-07-14)


### Bug Fixes

* **deps:** update dependency @types/node to v22.16.3 ([#220](https://github.com/IBM/networking-node-sdk/issues/220)) ([a7f242b](https://github.com/IBM/networking-node-sdk/commit/a7f242bebe43e63fde943692f191b37cf45af208))

## [0.36.1](https://github.com/IBM/networking-node-sdk/compare/v0.36.0...v0.36.1) (2025-06-17)


### Bug Fixes

* **deps:** update dependency @types/node to v22.15.32 ([#212](https://github.com/IBM/networking-node-sdk/issues/212)) ([35fc6dc](https://github.com/IBM/networking-node-sdk/commit/35fc6dc59821a6f21ce87b9bbeaaf314c258c9a7))
* **deps:** update dependency ibm-cloud-sdk-core to v5.4.0 ([#210](https://github.com/IBM/networking-node-sdk/issues/210)) ([f54b280](https://github.com/IBM/networking-node-sdk/commit/f54b280c2c78afc463d409bbe2db51861d1f282b))

# [0.36.0](https://github.com/IBM/networking-node-sdk/compare/v0.35.10...v0.36.0) (2025-06-16)


### Features

* direct link macsec changes ([#196](https://github.com/IBM/networking-node-sdk/issues/196)) ([6d935e9](https://github.com/IBM/networking-node-sdk/commit/6d935e95b86d219749fc761aa2c291fe418ba57c))

## [0.35.10](https://github.com/IBM/networking-node-sdk/compare/v0.35.9...v0.35.10) (2025-05-30)


### Bug Fixes

* **deps:** update dependency @types/node to v22.15.29 ([#207](https://github.com/IBM/networking-node-sdk/issues/207)) ([770674a](https://github.com/IBM/networking-node-sdk/commit/770674a9cee1d1a9cf2a722246dc7a382ba676ad))

## [0.35.9](https://github.com/IBM/networking-node-sdk/compare/v0.35.8...v0.35.9) (2025-05-27)


### Bug Fixes

* **deps:** update dependency @types/node to v22.15.21 ([#202](https://github.com/IBM/networking-node-sdk/issues/202)) ([5ed2a0e](https://github.com/IBM/networking-node-sdk/commit/5ed2a0eae202c1e793aec15b123aeddfb526ec55))

## [0.35.8](https://github.com/IBM/networking-node-sdk/compare/v0.35.7...v0.35.8) (2025-05-19)


### Bug Fixes

* **deps:** update dependency @types/node to v22.15.19 ([#199](https://github.com/IBM/networking-node-sdk/issues/199)) ([d1d1dc2](https://github.com/IBM/networking-node-sdk/commit/d1d1dc2f11ee61c10fd59512629ec8513ff702e5))

## [0.35.7](https://github.com/IBM/networking-node-sdk/compare/v0.35.6...v0.35.7) (2025-05-12)


### Bug Fixes

* **deps:** update dependency @types/node to v22.15.17 ([#194](https://github.com/IBM/networking-node-sdk/issues/194)) ([700e84e](https://github.com/IBM/networking-node-sdk/commit/700e84ebf139f6203603e6864910c887a54e6ebe))

## [0.35.6](https://github.com/IBM/networking-node-sdk/compare/v0.35.5...v0.35.6) (2025-05-06)


### Bug Fixes

* **deps:** update dependency @types/node to v22.15.12 ([#189](https://github.com/IBM/networking-node-sdk/issues/189)) ([d96ae2f](https://github.com/IBM/networking-node-sdk/commit/d96ae2f06cc5924a044033f54d88325e6fe1b619))

## [0.35.5](https://github.com/IBM/networking-node-sdk/compare/v0.35.4...v0.35.5) (2025-04-23)


### Bug Fixes

* **deps:** update dependency @types/node to v22 ([#175](https://github.com/IBM/networking-node-sdk/issues/175)) ([f17d4f8](https://github.com/IBM/networking-node-sdk/commit/f17d4f898ceb4c62f88aa7bae461e489afac477a))
* **deps:** update dependency @types/node to v22.14.1 ([#183](https://github.com/IBM/networking-node-sdk/issues/183)) ([5a63689](https://github.com/IBM/networking-node-sdk/commit/5a63689da5ee8de6d839cd2886b7548772cb6416))

## [0.35.4](https://github.com/IBM/networking-node-sdk/compare/v0.35.3...v0.35.4) (2025-04-08)


### Bug Fixes

* **deps:** update dependency @types/node to v20.17.30 ([#172](https://github.com/IBM/networking-node-sdk/issues/172)) ([1270f8e](https://github.com/IBM/networking-node-sdk/commit/1270f8eaee7bdf683e27197f59a57d8d1f7e661d))

## [0.35.3](https://github.com/IBM/networking-node-sdk/compare/v0.35.2...v0.35.3) (2025-03-11)


### Bug Fixes

* **deps:** update dependency @types/node to v20.17.24 ([#157](https://github.com/IBM/networking-node-sdk/issues/157)) ([5bc7d66](https://github.com/IBM/networking-node-sdk/commit/5bc7d66b4e83aa2a6fa7adc093f8a1fce28523fa))

## [0.35.2](https://github.com/IBM/networking-node-sdk/compare/v0.35.1...v0.35.2) (2024-08-27)


### Bug Fixes

* fixing vulnerability: server-side request forgery in axios ([#135](https://github.com/IBM/networking-node-sdk/issues/135)) ([b31748f](https://github.com/IBM/networking-node-sdk/commit/b31748f421e27fad05434bc8f82e97c54b90b86b))

## [0.35.1](https://github.com/IBM/networking-node-sdk/compare/v0.35.0...v0.35.1) (2024-08-27)


### Bug Fixes

* Updating ibm-cloud-sdk-core npm package version to fix vulnerability ([#136](https://github.com/IBM/networking-node-sdk/issues/136)) ([b3fd3a3](https://github.com/IBM/networking-node-sdk/commit/b3fd3a3c89dc793a577cc4c44abc6ca9797241be))


### Reverts

* Revert "fix: Updating ibm-cloud-sdk-core npm package version to fix vulnerabi…" (#137) ([e1b193e](https://github.com/IBM/networking-node-sdk/commit/e1b193e07fdc80795740146b868d9a85c4733f15)), closes [#137](https://github.com/IBM/networking-node-sdk/issues/137)

# [0.35.0](https://github.com/IBM/networking-node-sdk/compare/v0.34.0...v0.35.0) (2024-06-12)


### Features

* Added the new connection type - Redundant GRE ([#131](https://github.com/IBM/networking-node-sdk/issues/131)) ([64ae6ab](https://github.com/IBM/networking-node-sdk/commit/64ae6abe973e3c9ac3cfb3b497af10ec07dd003d))

# [0.34.0](https://github.com/IBM/networking-node-sdk/compare/v0.33.0...v0.34.0) (2024-03-22)


### Features

* order advance certificate ([#120](https://github.com/IBM/networking-node-sdk/issues/120)) ([cc7d321](https://github.com/IBM/networking-node-sdk/commit/cc7d3219124afca1bd56b4f4603133b62aaf0293))

# [0.33.0](https://github.com/IBM/networking-node-sdk/compare/v0.32.0...v0.33.0) (2024-03-15)


### Bug Fixes

* updating dependencies ([#127](https://github.com/IBM/networking-node-sdk/issues/127)) ([63ede7d](https://github.com/IBM/networking-node-sdk/commit/63ede7d77b8e3bb3eddf8044486a82456f9808c5))


### Features

* direct link changes build release ([65505ba](https://github.com/IBM/networking-node-sdk/commit/65505baa1106e9bf9028181b7927d2522e5e5ada))
* direct link changes build releases ([edde873](https://github.com/IBM/networking-node-sdk/commit/edde873b297d38c8f1e4e2ea5a45f7b98505b6f4))
* direct link provider latest spec ([b082ea1](https://github.com/IBM/networking-node-sdk/commit/b082ea13d8de9cb6a774746b415b5a3946a933af))

# [0.31.0](https://github.com/IBM/networking-node-sdk/compare/v0.30.0...v0.31.0) (2023-09-12)


### Features

* updating .secrets.baseline to suppress [secure] positives ([#115](https://github.com/IBM/networking-node-sdk/issues/115)) ([d89fa45](https://github.com/IBM/networking-node-sdk/commit/d89fa458c3903adac93dd43f2b7a6ce278456eac))

# [0.30.0](https://github.com/IBM/networking-node-sdk/compare/v0.29.0...v0.30.0) (2023-08-18)


### Features

* adding a debug line to the releaserc file ([98108ee](https://github.com/IBM/networking-node-sdk/commit/98108ee79aec2f8090ba26cd2aa8a5a0d853124e))

# [0.29.0](https://github.com/IBM/networking-node-sdk/compare/v0.28.0...v0.29.0) (2023-07-10)


### Features

* re-triggering the build ([#109](https://github.com/IBM/networking-node-sdk/issues/109)) ([5191be3](https://github.com/IBM/networking-node-sdk/commit/5191be35ed6b3041b894bdf3aaf42049cd762f10))

# [0.28.0](https://github.com/IBM/networking-node-sdk/compare/v0.27.2...v0.28.0) (2023-03-29)


### Features

* added DL BGP Route Filtering ([ca977d7](https://github.com/IBM/networking-node-sdk/commit/ca977d797eabc25cb4c29ee0a6ad8d6d06447691))

## [0.27.2](https://github.com/IBM/networking-node-sdk/compare/v0.27.1...v0.27.2) (2023-02-01)


### Bug Fixes

* **node16-18:** add node 16 and 18 like platform node sdk repo ([ca63c1d](https://github.com/IBM/networking-node-sdk/commit/ca63c1d272530493d77b2f8e934d40fe3fca041b))
* **node16-18:** explicitly install npm 8 before install ([b4e3b86](https://github.com/IBM/networking-node-sdk/commit/b4e3b86a13cc371aac1395f9a21486ad6d0bdd7d))
* **node16-18:** rm npm v8 install before_install; use jammy dist ([21eca4a](https://github.com/IBM/networking-node-sdk/commit/21eca4a06bdf083561b99046dedee66e47e84aef))

## [0.27.1](https://github.com/IBM/networking-node-sdk/compare/v0.27.0...v0.27.1) (2023-02-01)


### Bug Fixes

* **upgrade-node-core-signoff:** only install node_js 14 ([0d98780](https://github.com/IBM/networking-node-sdk/commit/0d98780f1d3a699e91f9220e762399d550fc072b))
* **upgrade-node-core-signoff:** update node engine from 10 to 14 ([dd7cd4e](https://github.com/IBM/networking-node-sdk/commit/dd7cd4e1ad6396af6266def06dcc657a0953bc76))
* **upgrade-node-core-signoff:** upgrade ibm-cloud-sdk-core to v4 ([f07cfc7](https://github.com/IBM/networking-node-sdk/commit/f07cfc7aecf8eab04888fb1f4ee5df45f404d2f9))
* **upgrade-node-core-signoff:** upgrade jest to v29 and typescript to v4 ([5b95bf9](https://github.com/IBM/networking-node-sdk/commit/5b95bf9894c6fb3514862cbae3610d4c20e46f53))

# [0.27.0](https://github.com/IBM/networking-node-sdk/compare/v0.26.0...v0.27.0) (2023-01-13)


### Bug Fixes

* addrssing the vulnerability that came through where jsonwebtoken… ([#93](https://github.com/IBM/networking-node-sdk/issues/93)) ([567a9c9](https://github.com/IBM/networking-node-sdk/commit/567a9c985ba13f249ed1273c96e8a2de16d4d645))


### Features

* **mtls:** adding Mtls ([da5aea8](https://github.com/IBM/networking-node-sdk/commit/da5aea8cd7ab0af53c8cffe17321213a0ae05a81))

# [0.26.0](https://github.com/IBM/networking-node-sdk/compare/v0.25.0...v0.26.0) (2022-12-21)


### Features

* **authOriginPull:** adding authenticated origin pull ([a3122ba](https://github.com/IBM/networking-node-sdk/commit/a3122baf8fdd5f40ea71b6917ae1073be0c4d653))

# [0.25.0](https://github.com/IBM/networking-node-sdk/compare/v0.24.0...v0.25.0) (2022-11-30)


### Features

* adding unbound GRE related changes ([#89](https://github.com/IBM/networking-node-sdk/issues/89)) ([f6f7735](https://github.com/IBM/networking-node-sdk/commit/f6f7735fa7120f82ddce4618f2d95ea4a5c808ab))

# [0.24.0](https://github.com/IBM/networking-node-sdk/compare/v0.23.0...v0.24.0) (2022-11-18)


### Features

* AS-Prepends added to direct link ([bbbae23](https://github.com/IBM/networking-node-sdk/commit/bbbae23ff9707c3968d30881f9a0894aed0a2f20))

# [0.23.0](https://github.com/IBM/networking-node-sdk/compare/v0.22.1...v0.23.0) (2022-07-21)


### Features

* Add support for cross account feature ([96ecf1a](https://github.com/IBM/networking-node-sdk/commit/96ecf1ad129f38628dbe793c13577eb89aaf4a13))
* **secondary zone:** added secondary zone ([36d59ce](https://github.com/IBM/networking-node-sdk/commit/36d59ceb16a03103adbcaa60f8e0d8032eda798f))

## [0.22.1](https://github.com/IBM/networking-node-sdk/compare/v0.22.0...v0.22.1) (2022-06-07)


### Bug Fixes

* minor tweak ([2ebbb7f](https://github.com/IBM/networking-node-sdk/commit/2ebbb7f7e4b5cf875855f9295f43e42fd8fea72c))
* minor tweak ([ca4db73](https://github.com/IBM/networking-node-sdk/commit/ca4db7336919737bd364c811950fa5494ce1de77))
* minor tweak ([839261d](https://github.com/IBM/networking-node-sdk/commit/839261daa38f485f28a195a686ad2885d86da887))
* minor tweak ([c1f5fda](https://github.com/IBM/networking-node-sdk/commit/c1f5fdab548530f04b5ea3a11e4be72bd548eef3))
* minor tweak ([13e16e2](https://github.com/IBM/networking-node-sdk/commit/13e16e29a61282a09671d2f22e25f819ed63ce0c))
* minor tweak ([099d747](https://github.com/IBM/networking-node-sdk/commit/099d74731527c8c0cb3baa74d14f850efcc5d3f8))
* minor tweak ([1ad17dc](https://github.com/IBM/networking-node-sdk/commit/1ad17dc500c416f793cd0e80309eaaf3b42e4142))
* minor tweak ([ecb4adf](https://github.com/IBM/networking-node-sdk/commit/ecb4adf89b529165a790bd2589c99f290d5de1a7))
* minor tweak ([660151a](https://github.com/IBM/networking-node-sdk/commit/660151a7389d190aa3fe3c24ac6a7ab3e392fa33))
* Packing does not respect root-level ignore files in workspace issue ([074e352](https://github.com/IBM/networking-node-sdk/commit/074e352e88421e0fba38fd5d16e2e9ed46863bb2))

# [0.22.0](https://github.com/IBM/networking-node-sdk/compare/v0.21.0...v0.22.0) (2022-05-05)


### Features

* **logpushapi:** added logpush ([14a92c3](https://github.com/IBM/networking-node-sdk/commit/14a92c391cbe4012074cee4a35b46cab789834f1))

# [0.21.0](https://github.com/IBM/networking-node-sdk/compare/v0.20.0...v0.21.0) (2022-03-26)


### Features

* Added Prefix-Filters API functionality with Integration Tests to Transit Node-SDK. ([#75](https://github.com/IBM/networking-node-sdk/issues/75)) ([0eeb54f](https://github.com/IBM/networking-node-sdk/commit/0eeb54f502f550fedd43c8e481531d7c495c788a))

# [0.20.0](https://github.com/IBM/networking-node-sdk/compare/v0.19.0...v0.20.0) (2022-02-04)


### Features

* Added Prefix -Filters API functionality and Integration Tests to Node Transit SDK. ([b882d00](https://github.com/IBM/networking-node-sdk/commit/b882d00538d1439e3ce629e1d0d6c75c88af507e))

# [0.19.0](https://github.com/IBM/networking-node-sdk/compare/v0.18.0...v0.19.0) (2022-02-02)


### Features

* add the changes to allow the provider to provide/edit the vlan while creating Direct Link gateways ([#67](https://github.com/IBM/networking-node-sdk/issues/67)) ([2739183](https://github.com/IBM/networking-node-sdk/commit/27391830dfcb6e026d248d9fafe1df0ef3840dce))

# [0.18.0](https://github.com/IBM/networking-node-sdk/compare/v0.17.0...v0.18.0) (2022-01-13)


### Features

* **Alerts and webhooks:** added Alerts and Webhooks ([4d2830e](https://github.com/IBM/networking-node-sdk/commit/4d2830e0066b0b23b3a7f30621ce0314dae6654e))

# [0.17.0](https://github.com/IBM/networking-node-sdk/compare/v0.16.0...v0.17.0) (2021-12-14)


### Bug Fixes

* Updated Node SDK per latest updates in sdk-core templates. ([9f8fe66](https://github.com/IBM/networking-node-sdk/commit/9f8fe66ae7eb6b2cf933e8a8b8d957bbadc40c47))


### Features

* **filters:** added filters ([92d2025](https://github.com/IBM/networking-node-sdk/commit/92d20250439d519cb7e46f5dfe02efe844b5d58a))

# [0.16.0](https://github.com/IBM/networking-node-sdk/compare/v0.15.0...v0.16.0) (2021-11-15)


### Features

* Added Gateway Route Reports Integration tests for NODE-SDK. ([e701db2](https://github.com/IBM/networking-node-sdk/commit/e701db29851ddecd7adc57295c29a20ca84465fa))

# [0.15.0](https://github.com/IBM/networking-node-sdk/compare/v0.14.0...v0.15.0) (2021-11-15)


### Features

* **http3:** added http3 setting ([52fe8f4](https://github.com/IBM/networking-node-sdk/commit/52fe8f4058b92269bed9fa6061527a88929d6567))

# [0.14.0](https://github.com/IBM/networking-node-sdk/compare/v0.13.0...v0.14.0) (2021-10-06)


### Features

* **DirectLink:** add the changes to updated BGP parameters - IP and ASN, Also enable/edit the BFD parameters ([daa4105](https://github.com/IBM/networking-node-sdk/commit/daa410583b7853b74e4e8cb1b1d87408c9d16f14))

# [0.13.0](https://github.com/IBM/networking-node-sdk/compare/v0.12.0...v0.13.0) (2021-09-16)


### Features

* SDK Custom Resolver Location as Optional ([2f82087](https://github.com/IBM/networking-node-sdk/commit/2f82087a1bd388e886371671b70716d012901424))

# [0.12.0](https://github.com/IBM/networking-node-sdk/compare/v0.11.0...v0.12.0) (2021-08-31)


### Features

* **DirectLink:** implement the DLaaS changes for Direct link gateway ([47878a4](https://github.com/IBM/networking-node-sdk/commit/47878a45ff3a7ca49fdeb1a2eb46539eab309d83))
* Support for directlink tgw connection type ([#50](https://github.com/IBM/networking-node-sdk/issues/50)) ([4a3bed9](https://github.com/IBM/networking-node-sdk/commit/4a3bed985ba6423c6dbf2af04270d4c2569986be))

# [0.11.0](https://github.com/IBM/networking-node-sdk/compare/v0.10.0...v0.11.0) (2021-08-16)


### Features

* **Custom Resolver:** Added SDK and envs ([bd34286](https://github.com/IBM/networking-node-sdk/commit/bd3428682f70e76f10d1599cb679dc947ef7be63))

# [0.10.0](https://github.com/IBM/networking-node-sdk/compare/v0.9.0...v0.10.0) (2021-06-25)


### Features

* **DirectLink:** implement BGP MD5 changes ([bd20885](https://github.com/IBM/networking-node-sdk/commit/bd2088567b8c565a3b342f12c01e6515a2929f68))

# [0.9.0](https://github.com/IBM/networking-node-sdk/compare/v0.8.0...v0.9.0) (2021-06-18)


### Features

* GRE tunnel support for Transit Gateway ([#39](https://github.com/IBM/networking-node-sdk/issues/39)) ([87b8bce](https://github.com/IBM/networking-node-sdk/commit/87b8bce5d6d4501506748d896e76c0ac07aa7f6d))

# [0.8.0](https://github.com/IBM/networking-node-sdk/compare/v0.7.0...v0.8.0) (2021-06-04)


### Features

* **DirectLink:** add the authentication_key for BGP MD5 authentication in directlink service ([e8c71b0](https://github.com/IBM/networking-node-sdk/commit/e8c71b0463282a2f04983b8675b7e87d95781a18))

# [0.7.0](https://github.com/IBM/networking-node-sdk/compare/v0.6.0...v0.7.0) (2021-06-02)


### Features

* added api sdk for dns services  ([#37](https://github.com/IBM/networking-node-sdk/issues/37)) ([affe4d6](https://github.com/IBM/networking-node-sdk/commit/affe4d6106f677e950d34efc453b2a076de7e93a))

# [0.6.0](https://github.com/IBM/networking-node-sdk/compare/v0.5.0...v0.6.0) (2021-04-30)


### Features

* implement 100g changes for DL SDK ([57904e0](https://github.com/IBM/networking-node-sdk/commit/57904e075539c428ae99ace953ea33a1443fd22d))

# [0.5.0](https://github.com/IBM/networking-node-sdk/compare/v0.4.2...v0.5.0) (2021-03-04)


### Features

* added api sdk for cloud internet services ([0b8f4ba](https://github.com/IBM/networking-node-sdk/commit/0b8f4ba8fb8f582f1275b53afd14179d361405c3))

## [0.4.2](https://github.com/IBM/networking-node-sdk/compare/v0.4.1...v0.4.2) (2020-11-12)


### Bug Fixes

* deprecated the bgp_base_cidr in direct link ([d5280b5](https://github.com/IBM/networking-node-sdk/commit/d5280b5b84942aba1e291dd4961515c94a596bfd))

## [0.4.1](https://github.com/IBM/networking-node-sdk/compare/v0.4.0...v0.4.1) (2020-10-30)


### Bug Fixes

* updated the macsec fields as per latest api spec ([0a5a848](https://github.com/IBM/networking-node-sdk/commit/0a5a84859049514270dff3bca2452e2a25d857c0))

# [0.4.0](https://github.com/IBM/networking-node-sdk/compare/v0.3.0...v0.4.0) (2020-10-30)


### Features

* added the support for macsec enabled gateway ([2e6be90](https://github.com/IBM/networking-node-sdk/commit/2e6be9004aacb04824e4df3ff72b1c3f11784ab9))

# [0.3.0](https://github.com/IBM/networking-node-sdk/compare/v0.2.0...v0.3.0) (2020-09-18)


### Features

* added the provider api sdk for direct link ([a3a3bb7](https://github.com/IBM/networking-node-sdk/commit/a3a3bb7cae7c5081154fed758253abe36537e8e4))

# [0.2.0](https://github.com/IBM/networking-node-sdk/compare/v0.1.0...v0.2.0) (2020-07-31)


### Features

* **direct-link:** Rename DirectLinkApisV1 to DirectLinkV1 ([56e55f8](https://github.com/IBM/networking-node-sdk/commit/56e55f80bb215d8c628395516d07c6d51f5795b1))

# [0.1.0](https://github.com/IBM/networking-node-sdk/compare/v0.0.2...v0.1.0) (2020-07-13)


### Features

* **build:** Build the first minor version ([2960945](https://github.com/IBM/networking-node-sdk/commit/29609452ff036f3aa3bc34e7f32a5e5a3f713fa1))

## [0.0.2](https://github.com/IBM/networking-node-sdk/compare/v0.0.1...v0.0.2) (2020-07-13)


### Bug Fixes

* **build:** add npm deployment to build ([264cb21](https://github.com/IBM/networking-node-sdk/commit/264cb21a1d7cfef0017f568c7da01c1211eae130))
