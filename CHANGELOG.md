# Changelog

## [1.4.1](https://github.com/Studio-Lemon/workflows/compare/v1.4.0...v1.4.1) (2026-12-30)


### Bug Fixes

* deploy only runtime files from the repository root ([#35](https://github.com/Studio-Lemon/workflows/issues/35)) ([d407683](https://github.com/Studio-Lemon/workflows/commit/d407683e777875716f9ee27d0f1c28f01a7cfa41))
* leave build files out of the theme deploy ([#34](https://github.com/Studio-Lemon/workflows/issues/34)) ([b562e60](https://github.com/Studio-Lemon/workflows/commit/b562e6080a7c279516d1fbe5f9c74f1e1a08095b))
* make spinup-deploy safer (C30, C31, C32) ([#32](https://github.com/Studio-Lemon/workflows/issues/32)) ([8ecf610](https://github.com/Studio-Lemon/workflows/commit/8ecf6103c9b2f5758e7bf78bf4c870d7b86ad247))

## [1.4.0](https://github.com/Studio-Lemon/workflows/compare/v1.3.0...v1.4.0) (2026-12-30)


### Features

* send wp-lemon diagnostics after a production deploy ([#30](https://github.com/Studio-Lemon/workflows/issues/30)) ([7e0b77e](https://github.com/Studio-Lemon/workflows/commit/7e0b77e9d8842dc22f076b44c756b72a8f540e88))

## [1.3.0](https://github.com/Studio-Lemon/workflows/compare/v1.2.1...v1.3.0) (2026-12-30)


### Features

* delete build artifacts after a successful theme deploy ([#29](https://github.com/Studio-Lemon/workflows/issues/29)) ([10aabda](https://github.com/Studio-Lemon/workflows/commit/10aabdab342c2133fb36dfe344f50b81d7556191))
* validate configuration and test the SSH connection before deploying ([#25](https://github.com/Studio-Lemon/workflows/issues/25)) ([e41fa89](https://github.com/Studio-Lemon/workflows/commit/e41fa8923acc47344c7cfe41a1ac33965bdab8a0))


### Bug Fixes

* allow SSH secrets stored only in GitHub environments ([#24](https://github.com/Studio-Lemon/workflows/issues/24)) ([b268e86](https://github.com/Studio-Lemon/workflows/commit/b268e86ee6cd138884b82b7bae365eec8bad94ec))
* stop the build when the Satispress token is missing ([#28](https://github.com/Studio-Lemon/workflows/issues/28)) ([fe36b04](https://github.com/Studio-Lemon/workflows/commit/fe36b04bb4480a71fd48f7b994630899bef94dc5))


### Performance Improvements

* build an authoritative Composer classmap in spinup-deploy ([#27](https://github.com/Studio-Lemon/workflows/issues/27)) ([7d4c95c](https://github.com/Studio-Lemon/workflows/commit/7d4c95c08e15d8f1534cc70a06f42d5ff5d6e3d7))

## [1.2.1](https://github.com/Studio-Lemon/workflows/compare/v1.2.0...v1.2.1) (2026-12-13)


### Miscellaneous Chores

* release 1.2.1 ([#20](https://github.com/Studio-Lemon/workflows/issues/20)) ([39feba8](https://github.com/Studio-Lemon/workflows/commit/39feba86907d3c3381ae8760bdac8b7bdad14daa))

## [1.2.0](https://github.com/Studio-Lemon/workflows/compare/v1.1.1...v1.2.0) (2026-12-13)


### Features

* add .gitattributes and workspace configuration for VS Code ([5b9204d](https://github.com/Studio-Lemon/workflows/commit/5b9204d9cec5b06b988cf0a1f0957f3d174a8b3a))
* add workspace configuration for project structure ([e09c06a](https://github.com/Studio-Lemon/workflows/commit/e09c06a20bbf728473b2d52804b3c3df9513eb2b))


### Bug Fixes

* align action versions, default plugin-release PHP to 8.3, add Dependabot (C18, C20, C21) ([#15](https://github.com/Studio-Lemon/workflows/issues/15)) ([21d670f](https://github.com/Studio-Lemon/workflows/commit/21d670f5fb5671f42411b51719be7585992a2a37))

## [1.1.1](https://github.com/Studio-Lemon/workflows/compare/v1.1.0...v1.1.1) (2026-12-13)


### Bug Fixes

* always exclude .git from the satispress rsync deploy ([#8](https://github.com/Studio-Lemon/workflows/issues/8)) ([a5657fa](https://github.com/Studio-Lemon/workflows/commit/a5657fa3ff2cd1c9c72ffcc846bfed1c00e8aa64))
* generate salts and WP_ENV for the initial .env, never overwrite it ([#11](https://github.com/Studio-Lemon/workflows/issues/11)) ([8ab0b5e](https://github.com/Studio-Lemon/workflows/commit/8ab0b5e8f8067d5faf783c37448c5f20c762ec38))
* only deploy to satispress when the release workflows run for a tag ([#10](https://github.com/Studio-Lemon/workflows/issues/10)) ([e556cb7](https://github.com/Studio-Lemon/workflows/commit/e556cb7d07bd0297fcda5c0f84da2030728e564d))

## [1.1.0](https://github.com/Studio-Lemon/workflows/compare/v1.0.0...v1.1.0) (2026-12-12)


### Features

* accept the satispress host as a secret in plugin and theme releases ([#6](https://github.com/Studio-Lemon/workflows/issues/6)) ([3f62436](https://github.com/Studio-Lemon/workflows/commit/3f6243676095be41f139806a29474d77235739e2))

## 1.0.0 (2026-12-12)


### Features

* add composer install option and PHP version input to plugin release workflow ([#2](https://github.com/Studio-Lemon/workflows/issues/2)) ([68bb970](https://github.com/Studio-Lemon/workflows/commit/68bb9701898b1ce3d55486d13a9338cd29836b56))
* add deployment of environment file for initial deploy ([3256fef](https://github.com/Studio-Lemon/workflows/commit/3256fef7c586f75d74090139befdeb1f818423b0))
* add plugin-update-checker sync workflow and associated action ([3a94251](https://github.com/Studio-Lemon/workflows/commit/3a94251d43f6c243f3617cd13199924bd1dfe38e))
* add Publish WP Lemon resources action and documentation ([1746ea7](https://github.com/Studio-Lemon/workflows/commit/1746ea7beb359142c291d16bbf5066cc6d23133e))
* add README for reusable workflows documentation ([fdb0c8f](https://github.com/Studio-Lemon/workflows/commit/fdb0c8f49066520cf24c70d46d47ffea55c47100))
* add reusable Release Please workflow and documentation ([b71f1a3](https://github.com/Studio-Lemon/workflows/commit/b71f1a35ddd8c7cb74dbbd6df01636cba536bb30))
* add reusable workflows for plugin release and initial deployment ([0ae4ffa](https://github.com/Studio-Lemon/workflows/commit/0ae4ffa31ab26b7ae2bb99ce26ba074d0088e1d4))
* add revision tracking for agent instructions in manifest ([293eafc](https://github.com/Studio-Lemon/workflows/commit/293eafcaf765c941fdcb402e18fc135969988aae))
* add rsync-to-satispress action for deploying themes and plugins ([bd2c4ad](https://github.com/Studio-Lemon/workflows/commit/bd2c4ad618cc38fac9e41481f41b423db8602806))
* add theme release workflow for automated ZIP creation and GitHub releases ([93b94f4](https://github.com/Studio-Lemon/workflows/commit/93b94f4ca14059cbd1326a0290d925f9541c205e))
* add validation for satispress inputs in plugin and theme release workflows ([d988ea8](https://github.com/Studio-Lemon/workflows/commit/d988ea8c7705911f4320d6241b9d1108642f84c2))
* add vendor exception handling for plugin-update-checker sync workflow ([c953719](https://github.com/Studio-Lemon/workflows/commit/c953719e357df32be6c38918e93dd89d1b13d99b))
* add versioned releases with Release Please ([#3](https://github.com/Studio-Lemon/workflows/issues/3)) ([c28c706](https://github.com/Studio-Lemon/workflows/commit/c28c70642894d7151c549597d86c3a6899e34355))
* consolidate and enhance deployment workflow by replacing initial deploy with a comprehensive deploy workflow ([d9e0c2f](https://github.com/Studio-Lemon/workflows/commit/d9e0c2f13e2d7bb29b15c8a660cc4809205ec6ec))
* enhance plugin and theme release workflows with Satispress deployment options ([bd2c4ad](https://github.com/Studio-Lemon/workflows/commit/bd2c4ad618cc38fac9e41481f41b423db8602806))
* update workflows to use remote_user secret for satispress deployments ([8630756](https://github.com/Studio-Lemon/workflows/commit/8630756d4c569bfa0590533aea985a11e30ce187))


### Bug Fixes

* add .git to rsync exclude switches in satispress deployment action ([319ee90](https://github.com/Studio-Lemon/workflows/commit/319ee905f7286234f3b9c5ec66ff38ba82ddf051))
* add check for wp spinupwp command before purging cache ([9da2a35](https://github.com/Studio-Lemon/workflows/commit/9da2a35bd5d9ee25ada534d388232d5adec390ec))
* add description for SATISPRESS_TOKEN in workflow secrets ([15adcca](https://github.com/Studio-Lemon/workflows/commit/15adccaa57d268262a094fe600042df9a4aa618d))
* add SSH key format validation step in deployment workflow ([0eaf6f7](https://github.com/Studio-Lemon/workflows/commit/0eaf6f72f634aeceac7cd1df481bcfc18a3a69d7))
* add step to download theme source files in deployment workflow ([44fdb65](https://github.com/Studio-Lemon/workflows/commit/44fdb6528a90494706d4392ab05825fb29550e6e))
* correct formatting for workflow_dispatch in release.yml ([6ae3330](https://github.com/Studio-Lemon/workflows/commit/6ae3330e5cf729cc4d7d81928b4b03db95526ebf))
* correct syntax for rsync switches in satispress deployment action ([6e4f89a](https://github.com/Studio-Lemon/workflows/commit/6e4f89a085bbf603dce4d9ee7f21c159bf6b3f0c))
* correct workflow trigger indentation for release events ([6f9c4da](https://github.com/Studio-Lemon/workflows/commit/6f9c4da3c0ed5dbc11c8a0e84a99680d5471b886))
* include web/wp directory in cache paths for PHP dependencies ([b416f31](https://github.com/Studio-Lemon/workflows/commit/b416f310f15e71e960034ca9e3b3eb30ba14f2e7))
* remove .git from rsync switches in satispress deployment action ([a2e7293](https://github.com/Studio-Lemon/workflows/commit/a2e72939d186147d2aa02abe20ea2777816cf6d0))
* remove conditional check for initial deploy in clear cache job ([a755271](https://github.com/Studio-Lemon/workflows/commit/a755271fd3c5fbac1dabedb50a8a249fa0251b68))
* remove optional SATISPRESS_TOKEN input and simplify dependency installation ([0ecfb6c](https://github.com/Studio-Lemon/workflows/commit/0ecfb6cbf7e9dd85270a9e39684b7240bdf30ef3))
* remove optional SATISPRESS_TOKEN input from workflow ([90af061](https://github.com/Studio-Lemon/workflows/commit/90af0611f5aa5685da88587a2f5738fa94477367))
* remove organization benefits and version pinning sections from README ([0a3720b](https://github.com/Studio-Lemon/workflows/commit/0a3720b2de28573f890ae1b4890b7bef85cea784))
* rename workflow from 'Release' to 'Create plugin release zip' for clarity ([57d2c09](https://github.com/Studio-Lemon/workflows/commit/57d2c09c06db9ba16dee5108a34bc7e44455b50f))
* replace caching with artifact upload for built theme assets in deployment workflow ([3976e09](https://github.com/Studio-Lemon/workflows/commit/3976e095b24cff43f32958838d28d2f711676371))
* update actions/cache version to v6 in PHP dependency caching step ([e2c5f76](https://github.com/Studio-Lemon/workflows/commit/e2c5f76db3f3fca9df76d6d880522ec95f3a019d))
* update build PHP dependencies step to remove initial deploy condition and add artifact upload for theme files ([a85f05e](https://github.com/Studio-Lemon/workflows/commit/a85f05ed1318c8fbb529c209c7b55754b9a54361))
* update cache paths for PHP dependencies to include plugins ([8839d02](https://github.com/Studio-Lemon/workflows/commit/8839d0299d054eab5001b0cc8c1f160e99601aed))
* update config file handling in deployment workflow ([d004591](https://github.com/Studio-Lemon/workflows/commit/d0045919e0d6208e3054496fca57b54f21d0c0ee))
* update default PHP version to 8.4 in plugin-update-checker sync workflow ([2eef975](https://github.com/Studio-Lemon/workflows/commit/2eef975e36b2b0314df8ebb3092e461cb34f0639))
* update Node.js setup action to version 7 in plugin release workflow ([49cd6b0](https://github.com/Studio-Lemon/workflows/commit/49cd6b08a8b981c99d216b13694b53ccd8e00699))
* update path for theme files in deployment step ([d82a458](https://github.com/Studio-Lemon/workflows/commit/d82a45814b759bacf12d24bc40b0279e1332a70c))
* update PHP cache key computation to use a dedicated step output ([0d983af](https://github.com/Studio-Lemon/workflows/commit/0d983af73bf99f00d41503d110db318c565114dc))
* update PHP dependency caching to use outputs for cache key ([eb9f99e](https://github.com/Studio-Lemon/workflows/commit/eb9f99eb66f80aa1ed9160c0dba9c4fdf0a7e945))
* update plugin release workflow to use Yarn for dependency management ([70fcbb1](https://github.com/Studio-Lemon/workflows/commit/70fcbb1120184a85bf3696e920211fa2f8a12916))
* update pull request check to only consider open requests in plugin-update-checker sync workflow ([57bbc6d](https://github.com/Studio-Lemon/workflows/commit/57bbc6d3701c707cadaf58af628eb39d790e096c))
* update rsync-deployments action to version 9 ([2c1936c](https://github.com/Studio-Lemon/workflows/commit/2c1936c7695a62bee4c668b9eb3d6a662dd6e251))
* update SATISPRESS_TOKEN description in workflow inputs ([ddfe4a7](https://github.com/Studio-Lemon/workflows/commit/ddfe4a75c2ef1ed4cd45180fcc168455d239c34b))
* update validation messages for remote_user input in release workflows ([cde1d64](https://github.com/Studio-Lemon/workflows/commit/cde1d6475f8de3d45255eac6a36db6f53ca8e3f5))
* update workflow syntax and dependencies in plugin, theme, and deploy workflows ([49530cf](https://github.com/Studio-Lemon/workflows/commit/49530cfac041a74c69554a469091a8aa50ee9ae8))
