# Changelog

## [1.9.5](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.9.4...v1.9.5) (2026-12-01)


### Bug Fixes

* **e2e:** merge main back into develop after a release ([#62](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/62)) ([c1bd4e8](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/c1bd4e8c1c239966a3c97d0d5759df327f43e376))

## [1.9.4](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.9.3...v1.9.4) (2026-12-01)


### Bug Fixes

* **deps:** update actions/create-github-app-token action to v3.4.0 ([0603545](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/06035453b2aebfbd65f3bb05af8945ec0f4aa11b))
* **frontend:** publish to S3 only when a new version is released ([#58](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/58)) ([7932060](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/79320602520e79fda5de37c5c009dd919027007b))

## [1.9.3](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.9.2...v1.9.3) (2026-11-26)


### Bug Fixes

* **frontend:** resolve the deployment app key from the environment ([#56](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/56)) ([1a2d4b2](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/1a2d4b2db2426fd0835fae773df02839831f242b))

## [1.9.2](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.9.1...v1.9.2) (2026-11-25)


### Bug Fixes

* **deps:** update group-update ([deb53ec](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/deb53ecb37c1c3f52a3dec604565d58aecf7c709))
* upload unhashed frontend files such as the service worker manifest with no-cache ([339bd1c](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/339bd1c49e529591ec54f6b5533968963b241bd7))

## [1.9.1](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.9.0...v1.9.1) (2026-11-25)


### Bug Fixes

* **e2e:** resolve the deployment app key from the environment ([#53](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/53)) ([ddfb860](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/ddfb860447dd5a98e8e85a85d06c5fcd9e4bb6eb))

## [1.9.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.8.0...v1.9.0) (2026-11-24)


### Features

* **backend:** read deployment secrets from the environment secrets of the repository ([d8a5f88](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/d8a5f880561dde73dda219dfc271196275ca6476))

## [1.8.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.7.0...v1.8.0) (2026-11-09)


### Features

* optional ECR pull role for the backend unit tests (A1A-312) ([#47](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/47)) ([3da47f4](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/3da47f44b288845b371b8c3f6b0afda049dd1024))

## [1.7.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.6.0...v1.7.0) (2026-10-28)


### Features

* allow private GitHub Packages dependencies in pnpm install ([#41](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/41)) ([307a961](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/307a961e0e7807b4a72a31c8e0cf27de21c36f16))

## [1.6.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.5.0...v1.6.0) (2026-10-27)


### Features

* pin external actions to full versions instead of major tags ([#39](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/39)) ([0a2a944](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/0a2a944581d4ac85a458a85902eae9a58e0a54f0))

## [1.5.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.4.0...v1.5.0) (2026-10-19)


### Features

* pin runners to ubuntu-26.04 instead of ubuntu-latest ([#37](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/37)) ([a1074a8](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/a1074a8028840b541a0f563928a6ce47c2771ac0))

## [1.4.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.3.0...v1.4.0) (2026-10-13)


### Features

* publish versioned S3 releases and promote to current ([f8c27a4](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/f8c27a4f364ea5d3bfbdd73da49d0bbe49266d39))
* set cache-control per release asset type to avoid CloudFront invalidation ([04de9c8](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/04de9c8f9baaa45cfad4950f919f4cb81ec14406))

## [1.3.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.2.1...v1.3.0) (2026-09-07)


### Features

* add opt-in integration test run to the backend pipeline ([#32](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/32)) ([882daba](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/882dabad62d6a27364bac1f7c1454859bdfd9d3c))

## [1.2.1](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.2.0...v1.2.1) (2026-08-19)


### Bug Fixes

* fixes merge back input variable for semver app id ([0dde54e](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/0dde54efc550f628721bf8a204b2946840985d5f))
* gate e2e semantic-release on all preceding checks ([#31](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/31)) ([327deec](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/327deec7ceb1ba6aab3e7abcbdab11408d389d07))

## [1.2.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.1.2...v1.2.0) (2026-07-28)


### Features

* add generic e2e test automation and ECS runner reusable workflows ([#28](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/28)) ([c6b64be](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/c6b64bea108bf1bb29729c02155f2542bdeda417))

## [1.1.2](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.1.1...v1.1.2) (2026-06-16)


### Bug Fixes

* skip build-and-push when semantic-release produces no version ([7bbf3f6](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/7bbf3f6736a58c1fa0ecc4ed1daf0a0ba71ac8f5))

## [1.1.1](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.1.0...v1.1.1) (2026-06-03)


### Bug Fixes

* use underscore separator for application version key in tfvars ([8addfb9](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/8addfb9a6ffa1eb09bba42cd2af51e26464a7333))

## [1.1.0](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.0.3...v1.1.0) (2026-06-02)


### Features

* support for docker image with node build A1-21 ([e2b55f9](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/e2b55f9a85aa419fb12ae5b864b04af7bcb8f00d))

## [1.0.3](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.0.2...v1.0.3) (2026-04-21)


### Bug Fixes

* add flag to enable build and push ([63895b9](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/63895b9f1efe04ec503625b6eb9c3980eb752718))

## [1.0.2](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.0.1...v1.0.2) (2026-04-21)


### Bug Fixes

* owasp dependency check, image push to ECR ([#20](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/20)) ([e40ddf1](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/e40ddf11778b2e745e1116a29d8f1aee1f9f4a4b))

## [1.0.1](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/compare/v1.0.0...v1.0.1) (2026-04-09)


### Bug Fixes

* **documentation:** improves documentation about jacoco with quarkus ([e132e37](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/e132e3735c00847f3e7e04e81d7e3046ae9a4091))
* run `mvn install` before OWASP dependency check to support multi module projects ([#19](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/issues/19)) ([6190d47](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/6190d471ee0ddeda9102c1d818e299f7da9f99a4))

## 1.0.0 (2026-04-07)


### Features

* **init:** adds initial gitlab workflows ([1ebc3c3](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/1ebc3c3a99946ed34dbd7b885daec766057e82cf))

## 1.0.0 (2026-04-07)


### Features

* **init:** adds initial gitlab workflows ([95ec132](https://github.com/blw-ofag-ufag/atlas-code-github-workflows/commit/95ec132daf0c7b98ed42d5b4f5efc40b603db619))
