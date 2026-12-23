# Changelog

## [5.0.0](https://github.com/H4ad/serverless-adapter/compare/v4.4.0...v5.0.0) (2026-12-23)


### ⚠ BREAKING CHANGES

* **network:** add contract for network
* **current-invoke:** drop setCurrentInvoke for runWithCurrentInvoke
* **node-version:** Drop nodejs

### Features

* **apollo-server:** drop support to v4 ([3a451cf](https://github.com/H4ad/serverless-adapter/commit/3a451cfc627ef1d78d6b0826d864f04576c2a2c6))
* **azure-http-trigger-v4:** add flag to handle body as uint8array ([3476bdd](https://github.com/H4ad/serverless-adapter/commit/3476bdd76f394a655c2d1412e04f559b5eb6ebca))
* **current-invoke:** drop setCurrentInvoke for runWithCurrentInvoke ([8025152](https://github.com/H4ad/serverless-adapter/commit/80251525ccaae5d3e550385ee8b07c0d39d6608e))
* **firebase-functions:** drop support for 4,5,6 ([e95a98e](https://github.com/H4ad/serverless-adapter/commit/e95a98ec6b9b9be70d49eb2f49b4c19d9b161dc4))
* **network:** add contract for network ([2670ac2](https://github.com/H4ad/serverless-adapter/commit/2670ac20d0cc2d49e23002a517fc8580577d0426))
* **node-version:** deprecate v18, v20 ([d1056a1](https://github.com/H4ad/serverless-adapter/commit/d1056a156047248f5a08fb944d56dd6476e38f86)), refs [#353](https://github.com/H4ad/serverless-adapter/issues/353)


### Bug Fixes

* **azure:** explicit support only for &gt;=2 and &lt;4 ([3b2b195](https://github.com/H4ad/serverless-adapter/commit/3b2b19502f2c623c8503288ff85a7b0079f65940))
* **default-handler:** support AWS Lambda Node.js 24 handler arity ([#379](https://github.com/H4ad/serverless-adapter/issues/379)) ([4333882](https://github.com/H4ad/serverless-adapter/commit/4333882ed057cd67cde7250fe9cde691f51d1abd))
* **network:** decode the chunked framing by length ([#427](https://github.com/H4ad/serverless-adapter/issues/427)) ([968748b](https://github.com/H4ad/serverless-adapter/commit/968748b60acd906ac3f154c2f20f8d00bdfb369c))
* **network:** give the fake sockets a writable length and high-water mark ([16976ea](https://github.com/H4ad/serverless-adapter/commit/16976ea836c2c009c5fac75d92409ac2d59b0007)), refs [#423](https://github.com/H4ad/serverless-adapter/issues/423)
* **response-stream:** forward the write callback on empty body responses ([cf47426](https://github.com/H4ad/serverless-adapter/commit/cf4742654d9f9d0a794ed5782de40341246c1a6f))
* **tsup:** disable minify ([524b12e](https://github.com/H4ad/serverless-adapter/commit/524b12e79f3ac200ae44f730e149ffb2176b09f7))


### Documentation

* **aws:** update throwOnChunkedTransferEncoding in docs ([b72add9](https://github.com/H4ad/serverless-adapter/commit/b72add932caf084dd41f6b5e1fcfdb79a7ff7f2d))


### Miscellaneous Chores

* bump @swc/core ([#466](https://github.com/H4ad/serverless-adapter/issues/466)) ([8800416](https://github.com/H4ad/serverless-adapter/commit/8800416673a5f74f0e97fdfe1775bbda415114a3))
* bump @swc/core in /benchmark in the production-dependencies group ([#451](https://github.com/H4ad/serverless-adapter/issues/451)) ([78423cb](https://github.com/H4ad/serverless-adapter/commit/78423cb3c0cbbc33857ea262847fcd6e86ea1564))
* bump @trpc/server from 10.45.2 to 10.45.3 ([#464](https://github.com/H4ad/serverless-adapter/issues/464)) ([a1042ee](https://github.com/H4ad/serverless-adapter/commit/a1042ee52a6dcff8dd5b4afe094b851aebc9934d))
* bump @xhmikosr/decompress from 10.0.1 to 10.2.1 in /benchmark ([615dc53](https://github.com/H4ad/serverless-adapter/commit/615dc530e6512cfe6ddcca71db0dd28a5be4d5c8))
* bump @xhmikosr/decompress from 11.1.3 to 11.1.4 in /benchmark ([#461](https://github.com/H4ad/serverless-adapter/issues/461)) ([780ea62](https://github.com/H4ad/serverless-adapter/commit/780ea6265ccd67ac70766da9b88e173934bf403d))
* bump actions/checkout from 6 to 7 ([#433](https://github.com/H4ad/serverless-adapter/issues/433)) ([d6f6efa](https://github.com/H4ad/serverless-adapter/commit/d6f6efa8ee08918897499b615e606ee1a6673710))
* bump actions/setup-node from 6 to 7 ([#435](https://github.com/H4ad/serverless-adapter/issues/435)) ([d4bc353](https://github.com/H4ad/serverless-adapter/commit/d4bc353b57f1cf7c1d9a20ea408315caf85348ce))
* bump body-parser and express in /benchmark ([b0b4099](https://github.com/H4ad/serverless-adapter/commit/b0b4099786ae39a8fca6f28df9e180a6910b5d75))
* bump body-parser from 2.3.0 to 2.4.0 in /benchmark ([#460](https://github.com/H4ad/serverless-adapter/issues/460)) ([e4290d5](https://github.com/H4ad/serverless-adapter/commit/e4290d5257093ae5fbfba23d2be26a15304d1acf))
* bump brace-expansion from 1.1.11 to 1.1.18 in /www ([b49fd7d](https://github.com/H4ad/serverless-adapter/commit/b49fd7da53617ee462f76681bff2c8664bc8373d))
* bump brace-expansion from 2.0.1 to 2.1.4 in /benchmark ([0e1f8ee](https://github.com/H4ad/serverless-adapter/commit/0e1f8ee00cfa11433a400e76128787786f5a1933))
* bump browserslist from 4.24.2 to 4.28.8 in /www ([f602f4d](https://github.com/H4ad/serverless-adapter/commit/f602f4d6fcb7481de833f12ac3e6011d0ee7f1b0))
* bump codecov/codecov-action from 7.0.0 to 7.1.1 ([#434](https://github.com/H4ad/serverless-adapter/issues/434)) ([9e7a9f4](https://github.com/H4ad/serverless-adapter/commit/9e7a9f49711c6a4e3c3377b2b26156707128bf2b))
* bump cross-spawn from 7.0.6 to 7.1.2 ([#454](https://github.com/H4ad/serverless-adapter/issues/454)) ([3d8083c](https://github.com/H4ad/serverless-adapter/commit/3d8083c277c4cf54f5e7046607fc912d87f5d21c))
* bump cross-spawn from 7.0.6 to 7.1.2 in /benchmark ([#465](https://github.com/H4ad/serverless-adapter/issues/465)) ([fdb7712](https://github.com/H4ad/serverless-adapter/commit/fdb77126bbeb78803d70ec491a96f56b01cff21c))
* bump cross-spawn from 7.0.6 to 7.1.2 in /www ([#459](https://github.com/H4ad/serverless-adapter/issues/459)) ([fe6d933](https://github.com/H4ad/serverless-adapter/commit/fe6d933a5335be6f7199dce7e1130a94bc29d0b9))
* bump es-toolkit from 1.53.0 to 1.54.0 ([#470](https://github.com/H4ad/serverless-adapter/issues/470)) ([6885524](https://github.com/H4ad/serverless-adapter/commit/688552491b7913ef1e820851d88b4ea437376c60))
* bump fast-xml-parser from 5.11.2 to 5.12.0 ([#449](https://github.com/H4ad/serverless-adapter/issues/449)) ([4132edc](https://github.com/H4ad/serverless-adapter/commit/4132edc582978d37ef3e9eecbc1581e4508e8439))
* bump file-type and @swc/cli in /benchmark ([a44e107](https://github.com/H4ad/serverless-adapter/commit/a44e1077574eb5454256fccc9e783841f7afeb76))
* bump glob from 10.4.5 to 14.0.6 ([#463](https://github.com/H4ad/serverless-adapter/issues/463)) ([efdaaa2](https://github.com/H4ad/serverless-adapter/commit/efdaaa2ad82960e5ec6f9312c20637f99cdad954))
* bump glob from 10.4.5 to 14.0.6 ([#468](https://github.com/H4ad/serverless-adapter/issues/468)) ([30f6c3a](https://github.com/H4ad/serverless-adapter/commit/30f6c3a7a6a8d38047164f86816fd4a9fa92f0f5))
* bump googleapis/release-please-action from 4 to 5 ([#432](https://github.com/H4ad/serverless-adapter/issues/432)) ([992b3d9](https://github.com/H4ad/serverless-adapter/commit/992b3d9f9976845005cc0f06fa13f84908c0f1f1))
* bump http-cache-semantics from 4.2.0 to 4.3.0 in /benchmark ([#471](https://github.com/H4ad/serverless-adapter/issues/471)) ([48f4534](https://github.com/H4ad/serverless-adapter/commit/48f4534106fad989ec556c49eee7e3b1fca449a8))
* bump http-proxy-middleware from 2.0.11 to 2.0.12 in /www ([#457](https://github.com/H4ad/serverless-adapter/issues/457)) ([fa426b6](https://github.com/H4ad/serverless-adapter/commit/fa426b6c99a8d7fb0af6aaf49d72b81cbc28e84b))
* bump joi from 18.2.1 to 18.3.1 ([#446](https://github.com/H4ad/serverless-adapter/issues/446)) ([0f9b2d0](https://github.com/H4ad/serverless-adapter/commit/0f9b2d01ef5dedda020dce6f818ffa99c227d970))
* bump micromatch from 4.0.5 to 4.0.8 in /www ([fcd122f](https://github.com/H4ad/serverless-adapter/commit/fcd122f690343c175ce64f5c1cff6ade6c2568e9))
* bump minimatch from 11.0.3 to 11.0.10 in /www ([#452](https://github.com/H4ad/serverless-adapter/issues/452)) ([cbd690b](https://github.com/H4ad/serverless-adapter/commit/cbd690b73a7d6cc9f8baa09e2a6c7d295f633929))
* bump node-forge from 1.4.2 to 1.4.3 ([#450](https://github.com/H4ad/serverless-adapter/issues/450)) ([e1f3de7](https://github.com/H4ad/serverless-adapter/commit/e1f3de7730462a1b53df47c6172b2230ac28c4ed))
* bump node-forge from 1.4.3 to 1.4.4 ([#453](https://github.com/H4ad/serverless-adapter/issues/453)) ([7d8a081](https://github.com/H4ad/serverless-adapter/commit/7d8a08102a1fb646d9a98b489f3791cf7f4b4238))
* bump pnpm/action-setup from 4 to 6 ([#447](https://github.com/H4ad/serverless-adapter/issues/447)) ([0eadb8d](https://github.com/H4ad/serverless-adapter/commit/0eadb8dec61068d95a38df0baa70a3fa0694bb69))
* bump postcss from 8.4.32 to 8.5.26 in /www ([a63d27e](https://github.com/H4ad/serverless-adapter/commit/a63d27ef15919912e9efe6cc38dc672637fdc3b0))
* bump postcss-selector-parser from 6.1.5 to 6.1.6 in /www ([#472](https://github.com/H4ad/serverless-adapter/issues/472)) ([589664d](https://github.com/H4ad/serverless-adapter/commit/589664dfeeed721a110e1edbf5d9dc2decec879e))
* bump qs, body-parser and express in /benchmark ([d0d9cb4](https://github.com/H4ad/serverless-adapter/commit/d0d9cb4c0e6055f743af22298c53e71a0202086d))
* bump semver in /www ([#467](https://github.com/H4ad/serverless-adapter/issues/467)) ([dcd86cc](https://github.com/H4ad/serverless-adapter/commit/dcd86cc94d825e49fc8c6c0b275e929baa18222e))
* bump terser from 5.51.2 to 5.51.4 in /www ([#456](https://github.com/H4ad/serverless-adapter/issues/456)) ([597f339](https://github.com/H4ad/serverless-adapter/commit/597f339f160a4aa37d6f4064c7ed597a3041ffc0))
* bump vite from 6.0.1 to 6.4.5 ([#445](https://github.com/H4ad/serverless-adapter/issues/445)) ([6632309](https://github.com/H4ad/serverless-adapter/commit/663230930be5cb03198427ede26296203965c498))
* bump vite from 6.4.5 to 6.4.6 ([#469](https://github.com/H4ad/serverless-adapter/issues/469)) ([2091e39](https://github.com/H4ad/serverless-adapter/commit/2091e3985e9eb8198e5df8e4da724c34298fdd42))
* bump ws from 7.5.13 to 7.5.14 in /www ([#458](https://github.com/H4ad/serverless-adapter/issues/458)) ([0ff358b](https://github.com/H4ad/serverless-adapter/commit/0ff358b69850bd1263b8dece0f79cefcb5cd709f))
* **dependabot:** reduce to weekly ([314f9d7](https://github.com/H4ad/serverless-adapter/commit/314f9d70ebecc78e6702c5b680803236a6cf6b2a))
* **oxc:** migrate from eslint/prettier ([a864b42](https://github.com/H4ad/serverless-adapter/commit/a864b42417b68264492486cb1d7115c45ebb09f9))
* **types:** fix issues with joi/hapi on typecheck ([cc06eab](https://github.com/H4ad/serverless-adapter/commit/cc06eab3d5e139b636430cd7a9b22faa29aca72e))
* update the www and benchmark dependencies and move the suites to bench-node ([#440](https://github.com/H4ad/serverless-adapter/issues/440)) ([362fd08](https://github.com/H4ad/serverless-adapter/commit/362fd08516587c9a1cb713e9ef5d3e6f3376bda3))
* **www:** bump to v22 ([ecf53f4](https://github.com/H4ad/serverless-adapter/commit/ecf53f45c74d7bf5bfe5fb6307e0d6a4dcc19cbb))


### Tests

* **issue-262:** cover trailing headers in the stream response ([#441](https://github.com/H4ad/serverless-adapter/issues/441)) ([b03563d](https://github.com/H4ad/serverless-adapter/commit/b03563d5284a5dcc7aa216a0049ce8cdad94f2c3))


### Build System

* **deps:** replace npm with pnpm ([#442](https://github.com/H4ad/serverless-adapter/issues/442)) ([c0280bc](https://github.com/H4ad/serverless-adapter/commit/c0280bc5006ab1338fa2ffd6f0fec72ff0e8996f))


### Continuous Integration

* add release pipeline for hotfixes and old-line patches ([#425](https://github.com/H4ad/serverless-adapter/issues/425)) ([309f311](https://github.com/H4ad/serverless-adapter/commit/309f311f6036f37dbd02ce6c6a8480831b3ece88))
* auto-merge Dependabot patch and minor updates after CI passes ([#473](https://github.com/H4ad/serverless-adapter/issues/473)) ([7b44e09](https://github.com/H4ad/serverless-adapter/commit/7b44e09da5d8fb7bd8c92c6f11436d7d050043e3))
* **codecov:** bump to v7 ([9a258a2](https://github.com/H4ad/serverless-adapter/commit/9a258a2e2414ead37fd1e112574511bf2adddb58))
* **dependabot:** group weekly npm and actions updates and ignore majors ([#431](https://github.com/H4ad/serverless-adapter/issues/431)) ([673f219](https://github.com/H4ad/serverless-adapter/commit/673f219bd5ebe4e8df94292c3588dec7468a879d))
* **docs:** bump ubuntu to latest ([3abab65](https://github.com/H4ad/serverless-adapter/commit/3abab65593ba5c990f03acb8ce99926fdd8db6b5))
* **release:** enable trusted publish ([1e84e31](https://github.com/H4ad/serverless-adapter/commit/1e84e31248a412fb4db2a92bb4244e7344d98398))
* **release:** publish from node 24 so npm supports trusted publishing ([#430](https://github.com/H4ad/serverless-adapter/issues/430)) ([79d5e8b](https://github.com/H4ad/serverless-adapter/commit/79d5e8b0badc4e679a573ae6f3c5b3fc60e910e6))
* **release:** use release ci without token ([d92d680](https://github.com/H4ad/serverless-adapter/commit/d92d680fda10f365f92e78567f4201ce7b3145e8))
* **workflows:** update versions ([6a993d3](https://github.com/H4ad/serverless-adapter/commit/6a993d3aaa0de836b95f8ff1ae0c7cdbb7cef4bd))

## [4.4.0](https://github.com/H4ad/serverless-adapter/compare/v4.3.2...v4.4.0) (2024-12-01)


### Features

* **express-v5:** added support to express v5 and body-parser v2 ([e435b97](https://github.com/H4ad/serverless-adapter/commit/e435b97e09783de62801374a1fb365c553ed4833))
* **fastify-v5:** ensure support to fastify v5 ([bd09e46](https://github.com/H4ad/serverless-adapter/commit/bd09e4685a78f12851ab0f99fab19dae26c52d8d))
* **firebase:** ensure support to v5 and v6 sdk ([bc6886e](https://github.com/H4ad/serverless-adapter/commit/bc6886eadab75c7f18e3e9c2bcc886ec3b7f714c))


### Miscellaneous Chores

* bump cross-spawn and @swc/cli in /benchmark ([0e4db68](https://github.com/H4ad/serverless-adapter/commit/0e4db6820ab0836f1e2dfbe60dc692288f0c7157))
* bump cross-spawn from 7.0.3 to 7.0.6 in /www ([ce1d0cd](https://github.com/H4ad/serverless-adapter/commit/ce1d0cdb27133402ed624fb3fba96caed95fa905))
* bump micromatch from 4.0.5 to 4.0.8 in /benchmark ([1ddc2a9](https://github.com/H4ad/serverless-adapter/commit/1ddc2a990f868e63d6f8c29b65e4f7a0056736f4))
* bump webpack from 5.89.0 to 5.96.1 in /www ([47392b0](https://github.com/H4ad/serverless-adapter/commit/47392b0bbd973ad06a30e364e334444144559944))
* **http-deepkit:** ensure is working with version 1.0.1-alpha-155 ([b1ee6d4](https://github.com/H4ad/serverless-adapter/commit/b1ee6d4beb3219b7d63350502073530c637c826b))
* **packages:** bump lib package versions ([15bc6ad](https://github.com/H4ad/serverless-adapter/commit/15bc6ad7baae905971c04c88337c563fe65e913c))

## [4.3.2](https://github.com/H4ad/serverless-adapter/compare/v4.3.1...v4.3.2) (2024-11-09)


### Continuous Integration

* **coverage:** do not fail when fail coverage & fix issue with test ([ff9702b](https://github.com/H4ad/serverless-adapter/commit/ff9702b38da650b94935481be54618a0fd765e6b))

## [4.3.1](https://github.com/H4ad/serverless-adapter/compare/v4.3.0...v4.3.1) (2024-11-09)


### Miscellaneous Chores

* bump cookie and express in /www ([22d850f](https://github.com/H4ad/serverless-adapter/commit/22d850fab96240c110ee6fbc75473c8bbefd11c2))
* bump serve-static and express in /benchmark ([249af0c](https://github.com/H4ad/serverless-adapter/commit/249af0c9d3dfa1f5fda23f8a49f720f3c96c4f07))
* **codecov:** fix issues with upload coverage ([4b5b39e](https://github.com/H4ad/serverless-adapter/commit/4b5b39e7c54d5b37913a9d7866a626515b8c06b6))
* **reflect-metadata:** allow more general versions for reflect metadata ([816cc51](https://github.com/H4ad/serverless-adapter/commit/816cc51afee8024907eb399ed9fe625f828c98ad))

## [4.3.0](https://github.com/H4ad/serverless-adapter/compare/v4.2.3...v4.3.0) (2024-09-18)


### Features

* **aws-stream-handler:** add flag to customize callbackWaitsForEmptyEventLoop ([#264](https://github.com/H4ad/serverless-adapter/issues/264)) ([30a59f9](https://github.com/H4ad/serverless-adapter/commit/30a59f99e83cd16f5a7c37bc4296f7501f59fd36))

## [4.2.3](https://github.com/H4ad/serverless-adapter/compare/v4.2.2...v4.2.3) (2024-09-09)


### Bug Fixes

* **response-stream:** improve chunk identification (fixes [#260](https://github.com/H4ad/serverless-adapter/issues/260)) ([2aa474e](https://github.com/H4ad/serverless-adapter/commit/2aa474e02c533d31b5086866a78afdedd3058f04))


### Documentation

* **response-stream:** add comments and references explaining implementation ([d39db53](https://github.com/H4ad/serverless-adapter/commit/d39db532a2ca9ebd7754dd364f88cf8bf0ed0a18))


### Tests

* **response-stream:** test eagerly flushed headers ([0f33c29](https://github.com/H4ad/serverless-adapter/commit/0f33c29e2bfc99194c61887bb908763625e357b7))

## [4.2.2](https://github.com/H4ad/serverless-adapter/compare/v4.2.1...v4.2.2) (2024-09-06)


### Bug Fixes

* **apig-v1-adapter:** lowercase request headers ([4fbb588](https://github.com/H4ad/serverless-adapter/commit/4fbb5880283ba0fad54374baeb572ca706b804e6))


### Documentation

* fix Apollo Server package name in npm command ([4d4cece](https://github.com/H4ad/serverless-adapter/commit/4d4ceced9d2f882f7431830134d293c187aff4f3))
* **getting-started:** update npm install command ([ee4661f](https://github.com/H4ad/serverless-adapter/commit/ee4661fc3a7a3d518d4ff3f4ff033ce5a01066ba))


### Miscellaneous Chores

* bump express from 4.18.2 to 4.19.2 in /benchmark ([98e84d1](https://github.com/H4ad/serverless-adapter/commit/98e84d1a6cb7d05bab6506bf2225573c8bd6e50d))

## [4.2.1](https://github.com/H4ad/serverless-adapter/compare/v4.2.0...v4.2.1) (2024-02-29)


### Bug Fixes

* **response-stream:** fix response with no content doesn't correctly end the writable stream ([bded8cf](https://github.com/H4ad/serverless-adapter/commit/bded8cfe32a853529fea7334658709b12b2971e1))


### Code Refactoring

* **apollo-server-mutation:** better types for adapter ([79f3383](https://github.com/H4ad/serverless-adapter/commit/79f33833c4368282d421495b6f7a70a700bd06bb))
* **response-stream:** avoid creating object on log while parsing headers ([1effcae](https://github.com/H4ad/serverless-adapter/commit/1effcaebf23e83188d4836693428f1953d0403be))


### Tests

* **all:** cleaning tests and fixing ts issues ([c3dcfff](https://github.com/H4ad/serverless-adapter/commit/c3dcfff58ac3bc29294337abd074c567724a8198))
* **aws-stream:** add tests to cover [#206](https://github.com/H4ad/serverless-adapter/issues/206) ([c853149](https://github.com/H4ad/serverless-adapter/commit/c853149a6295f015b467825f20a60790cb346f65))

## [4.2.0](https://github.com/H4ad/serverless-adapter/compare/v4.1.0...v4.2.0) (2024-01-08)


### Features

* **frameworks:** added support for polka ([39377cb](https://github.com/H4ad/serverless-adapter/commit/39377cb16b20bdba7b724663b8076a6a394851a6))


### Miscellaneous Chores

* bump @apollo/server from 4.9.5 to 4.10.0 ([cf4e1d9](https://github.com/H4ad/serverless-adapter/commit/cf4e1d9485fe174c68ae1b70dc2c6d6e7a220c02))
* bump @rushstack/node-core-library from 3.62.0 to 3.63.0 ([19c88e0](https://github.com/H4ad/serverless-adapter/commit/19c88e01c74a8e4735ba66f6b5b77b2cbd579897))
* bump @vitest/coverage-v8 from 1.1.0 to 1.1.3 ([3e67b23](https://github.com/H4ad/serverless-adapter/commit/3e67b23dba80b00c65667c312578f07d39111919))
* bump eslint-plugin-prettier from 5.1.1 to 5.1.2 ([83fc5e5](https://github.com/H4ad/serverless-adapter/commit/83fc5e5cac5a08701815a6c73563a51866fdcbf9))
* bump fastify from 4.25.1 to 4.25.2 ([e048b11](https://github.com/H4ad/serverless-adapter/commit/e048b117034c2f4e7f3b25467dd24fa3b754e684))
* bump follow-redirects from 1.15.3 to 1.15.4 in /www ([af12bbd](https://github.com/H4ad/serverless-adapter/commit/af12bbd55d264dc2be668e24cb1f551e333f33ba))
* bump koa from 2.14.2 to 2.15.0 ([164c97b](https://github.com/H4ad/serverless-adapter/commit/164c97ba10e6d0ee4661bc980d279262f4a982c1))
* bump vite from 5.0.10 to 5.0.11 ([0478492](https://github.com/H4ad/serverless-adapter/commit/04784922a49429a57f9bbbd4773e42c069ce2cca))

## [4.1.0](https://github.com/H4ad/serverless-adapter/compare/v4.0.1...v4.1.0) (2024-01-03)


### Features

* **network:** support buffering transfer-encoding: chunked ([f19ffd1](https://github.com/H4ad/serverless-adapter/commit/f19ffd1f6b2da4cccbd2be6e48429c566719ade6))

## [4.0.1](https://github.com/H4ad/serverless-adapter/compare/v4.0.0...v4.0.1) (2023-12-26)


### Bug Fixes

* **ci:** missing build part while releasing new version ([5b7d184](https://github.com/H4ad/serverless-adapter/commit/5b7d18410acdc0aa547de2db63cf6347a5715b58))


### Documentation

* **blog:** added note about bug related to missing package files ([1d75d91](https://github.com/H4ad/serverless-adapter/commit/1d75d91fe8863c45ae2a7abe44aec6d51d96e44d))

## [4.0.0](https://github.com/H4ad/serverless-adapter/compare/v3.2.0...v4.0.0) (2023-12-26)


### ⚠ BREAKING CHANGES

* Now we support dual package publish, and the import can fail.

### Features

* added support for dual package publish ([dd0803f](https://github.com/H4ad/serverless-adapter/commit/dd0803ff5ebcabf22120da88b74a720c3661f846))


### Bug Fixes

* **dual-package-publish:** issue with imports lib when moduleResolution is node ([4dac8aa](https://github.com/H4ad/serverless-adapter/commit/4dac8aa07ef015f3b0fd8f8d766705271e93c111))


### Documentation

* **blog:** added blogpost about dual package publish ([006e8a9](https://github.com/H4ad/serverless-adapter/commit/006e8a94b02152e4857cda7951e285ff2b449430))
* updated documentation for dual package publish ([03ee217](https://github.com/H4ad/serverless-adapter/commit/03ee21746bee785d840ab26a1ec5ddf2bd6dea90))


### Continuous Integration

* **release:** fixed issue with release-please skipping release ([8dfb582](https://github.com/H4ad/serverless-adapter/commit/8dfb582742481f7e37e076f00c51d32907f401fd))

## [3.2.0](https://github.com/H4ad/serverless-adapter/compare/v3.1.0...v3.2.0) (2023-12-22)


### Features

* **firebase:** bump supported firebase functions to 4.x ([b717240](https://github.com/H4ad/serverless-adapter/commit/b717240a808d7d81905745347b17969e7caaf6f5))


### Documentation

* **readme:** removed semantic release badge ([fe85304](https://github.com/H4ad/serverless-adapter/commit/fe8530439df4ed48d3542127227ae98954fd84a5))


### Miscellaneous Chores

* **benchmark:** bump package versions ([b6aa539](https://github.com/H4ad/serverless-adapter/commit/b6aa539bb499fcadd2393c7bf010dfe6d726f2d5))
* bootstrap releases for path: . ([e68506e](https://github.com/H4ad/serverless-adapter/commit/e68506ea9c5a5fb8492b7cc7bb03400c95700668))
* bump @apollo/server from 4.7.4 to 4.9.3 ([52c8b83](https://github.com/H4ad/serverless-adapter/commit/52c8b83db4d8b80120aea6ccb32e8b4580466168))
* bump semver from 5.7.1 to 5.7.2 in /benchmark ([0a6a3e0](https://github.com/H4ad/serverless-adapter/commit/0a6a3e0a0e536f43e2c61f307f955b01a97e1169))
* bump semver from 5.7.1 to 5.7.2 in /www ([49c7baf](https://github.com/H4ad/serverless-adapter/commit/49c7baf364e251d78da4349ab35c6b69837a003d))
* bump vite from 4.3.5 to 4.4.9 ([ecd1252](https://github.com/H4ad/serverless-adapter/commit/ecd125253229ed032f21606238fbc27fc74d5e95))
* bump vite from 4.4.9 to 5.0.10 ([8eadf40](https://github.com/H4ad/serverless-adapter/commit/8eadf405eea86facff1268b9fb4d5d153a873fbb))
* bump word-wrap from 1.2.3 to 1.2.4 ([218d3a9](https://github.com/H4ad/serverless-adapter/commit/218d3a906c0b18156110c4c8fe155d0f183fca29))
* **docs:** update to docusaurus v3 ([51a104e](https://github.com/H4ad/serverless-adapter/commit/51a104e000e867ae3601a70408cec8d0ab2d8cc3))
* **package:** bump package versions ([fe0a0fc](https://github.com/H4ad/serverless-adapter/commit/fe0a0fc35c687037dfa172dbb667c4451d539ad8))
* **release-please:** set latest version ([69110ec](https://github.com/H4ad/serverless-adapter/commit/69110ec1f418831ac4a49545d1bf40c291212293))
* **semantic-release:** removed unused package ([2c60275](https://github.com/H4ad/serverless-adapter/commit/2c602753ecd3fcdff23567ec8a77e317ebd7f9fe))


### Continuous Integration

* **codeql:** run only when changing code files ([93d8f1c](https://github.com/H4ad/serverless-adapter/commit/93d8f1c029e2c84e5c4b1366ecddc9b1b11c6fa5))
* **codeql:** updated configuration ([9ffa3e8](https://github.com/H4ad/serverless-adapter/commit/9ffa3e8b5f4c7df8772cd64ef8640646879f713f))
* **docs:** only trigger when update workflows of docs ([c1e7f8a](https://github.com/H4ad/serverless-adapter/commit/c1e7f8aefdaf18a12f5a26c2b0cbc94f4c830322))
* **pr:** only run when update specific files ([0085520](https://github.com/H4ad/serverless-adapter/commit/0085520b20edb0a33111bdb7780195805d31b0af))
* **pr:** stop running the pr on main ([7c7a05a](https://github.com/H4ad/serverless-adapter/commit/7c7a05a78928a2ef96d67dae38f6f56b25361575))
* **release-please:** try fix issues with release please config ([46577f2](https://github.com/H4ad/serverless-adapter/commit/46577f2c79bcc9f20b9925f6fa629f534d63a4f9))
* **release:** added coverage ([57f1e09](https://github.com/H4ad/serverless-adapter/commit/57f1e09d63936546764708880e5dd5e799c332b6))
* **release:** added provenance during publish ([1161e42](https://github.com/H4ad/serverless-adapter/commit/1161e4227fb63ad272ba740ba186de63d40955c3))
* **release:** include all commits on release ([9185a0b](https://github.com/H4ad/serverless-adapter/commit/9185a0b6ab34174905669cfdd084b2cc9afe54bb))
* **release:** moved configuration to the correct place ([b8c6156](https://github.com/H4ad/serverless-adapter/commit/b8c6156eb3d7df06f1c370965e91abc850217adc))
* **release:** use release manager instead of merge-and-release ([ef278e6](https://github.com/H4ad/serverless-adapter/commit/ef278e6efc2732e5e21d2e3ae9d32fb96ac1edc2))
* **workflows:** bump action versions ([647e694](https://github.com/H4ad/serverless-adapter/commit/647e694ce6919925c5df4188450e49faa5ec3fc8))

CHANGES:

## [3.1.0](https://github.com/H4ad/serverless-adapter/compare/v3.0.0...v3.1.0) (2023-07-01)


### Bug Fixes

* **build:** disable minify identifiers ([0a285a6](https://github.com/H4ad/serverless-adapter/commit/0a285a6b2249d56ce39a762872bcc7cfb4515f8c))
* **package:** types not being emitted ([2bc1244](https://github.com/H4ad/serverless-adapter/commit/2bc124456f41855798ed7d5c4a132b2d83bf16fd))


### Features

* **aws:** added adapter for request lambda edge ([b8791da](https://github.com/H4ad/serverless-adapter/commit/b8791da9c4718a837d9ae01d89bba7b30067dc52))

## [3.0.0](https://github.com/H4ad/serverless-adapter/compare/v2.17.0...v3.0.0) (2023-06-09)


### Bug Fixes

* **api-gateway-v1:** probably missing query string value when multiple ([78b9f18](https://github.com/H4ad/serverless-adapter/commit/78b9f18dfb8a459f0c1557fdf702f68a078c098b))


* perf(api-gateway-v2)!: single pass when collecting headers and cookies on response ([3d65895](https://github.com/H4ad/serverless-adapter/commit/3d65895f174db00e2e45b3626223874a2d71f40a))
* refactor(core)!: removed support for regex on binary validation and case-sensitive headers ([4fb3a39](https://github.com/H4ad/serverless-adapter/commit/4fb3a39f0434d29d66b018f451698954ecbf3ed4))
* chore(nodejs)!: deprecate node 12.x, 14.x and 16.x ([4c734d4](https://github.com/H4ad/serverless-adapter/commit/4c734d4fed3bb9384b514ccf28d41f34c5360b76))


### Features

* **trpc:** bump support for 10.x ([5d3124a](https://github.com/H4ad/serverless-adapter/commit/5d3124a115dc44099fc681eec9592636374f85b8))


### Performance Improvements

* **api-gateway-v1:** faster getRequest ([70f7020](https://github.com/H4ad/serverless-adapter/commit/70f7020e347e57417920b32eb68d4456df7db246))
* **api-gateway-v2:** faster getRequest method ([3b08708](https://github.com/H4ad/serverless-adapter/commit/3b087087af1873414c85c8db09b5867c0752ab56))
* **aws:** optimized strip base path ([f72967a](https://github.com/H4ad/serverless-adapter/commit/f72967afaa1cdc4dbc95cc2298d560dc21b27884))
* **default-handler:** always log using fn ([36950b3](https://github.com/H4ad/serverless-adapter/commit/36950b36e246a43dc45d2d9ef2d989402eef916b))
* **headers:** use object.keys + reduce instead of entries ([41339c6](https://github.com/H4ad/serverless-adapter/commit/41339c681f52b05328097a8b4cbb9cf27e704a84))
* **logger:** faster logger ([103817c](https://github.com/H4ad/serverless-adapter/commit/103817c7a284dabedb78807d6db7fbf2ed42ed75))
* **optional:** use strict equal instead of typeof ([1fba12c](https://github.com/H4ad/serverless-adapter/commit/1fba12c6e22089376437a8976971ad30df1283e1))
* **tsconfig:** do not use define because is slower ([35ce7c7](https://github.com/H4ad/serverless-adapter/commit/35ce7c738b69a39b7179f1d8cae40924967ad0cd))


### Tests

* **vitest:** replaced jest for vitest ([7505fad](https://github.com/H4ad/serverless-adapter/commit/7505fad2b3078aabbc72c105033043c597842933))


### BREAKING CHANGES

* now we don't flatten the headers
* now regex is not support anymore due the slow performance and we don't lower case
all the headers, so the content-encoding and content-type must be lowercase
* **vitest:** removed support for fastify 3.0.0 & hapi 20.x & firebase-admin < 11
* Now we will no longer support old nodejs versions
