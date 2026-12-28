# Changelog

## [1.1.0](https://github.com/FelipeFuhr/ffreis-workflows-container/compare/v1.0.0...v1.1.0) (2026-12-28)


### Features

* **ci:** add BuildKit secret-mount support for private Go modules ([#75](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/75)) ([f242b16](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/f242b1658da7d139e40d8e6c3fd6c9c94834f013))


### Bug Fixes

* **ci:** remove redundant standalone scorecards.yml ([#69](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/69)) ([6cbab16](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/6cbab163e7953507f10c46e28f0f855fd6269254))
* **ci:** scatter this repo's monthly schedule off the shared fixed time ([#80](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/80)) ([e8ba555](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/e8ba5554283514579ff13ae5f47e987444ff1cd6))
* **container-build:** add top-level permissions + actions: read ([#71](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/71)) ([de0dcba](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/de0dcbae82bebf5a507be774c395216dc761285d))
* **container-build:** declare actions: read at workflow level, not only on the job ([#76](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/76)) ([acd1d62](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/acd1d622a8b6e1bdb5ed2daa7704e6d11e32b89a))
* **container-build:** drop the callee-side concurrency group ([#77](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/77)) ([26c56b8](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/26c56b89acf37eb6531ac3ec472cb8a4b751a922))
* **make:** move pin comments off the assignment line ([#74](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/74)) ([94314c1](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/94314c1aee59e0f5455c2025dd097f5194f3d0cc))
* **sign:** log in to the registry, and run the fixture as nobody ([#79](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/79)) ([8fdbca5](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/8fdbca56864869c03c4bcfa2b2aeea2b739d1db7))

## 1.0.0 (2026-08-01)


### Features

* add workflows ([df7466d](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/df7466d97f7b794c65bf418167df8b0dc5236bde))
* ci improvements ([3b574d7](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/3b574d7e4297a612aac90a6cd8f6b5b993191252))
* **deps:** migrate to ffreis-platform-standards ([#26](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/26)) ([dd6058f](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/dd6058f6973b61b3006a0b41ad9632d45154a168))
* first commit ([12a5076](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/12a5076079f94cfa24d31d73c2fdfec9186e1f1e))
* first commit ([6720fee](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/6720fee4754f33dc915f32cd53eeff6a8de00884))
* first commit ([04fcc96](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/04fcc967c1b7895c52734e01c0dace63ab357d2d))
* fixes ([940e2f0](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/940e2f010b6e974fbacb7cd6c033c5964493a605))
* fixes ([bb2dfeb](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/bb2dfebb1416ec1de26b9c1c2031a098230f8d84))
* fixes ([4d4d84f](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/4d4d84fc07dfb1f460235ba57e36841a7c8d473e))
* improve hooks ([f9fd2f1](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/f9fd2f1411ca9f4ca5e0de2256a556a7fce990bb))
* migrate to platform standards ([#32](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/32)) ([db7f223](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/db7f223387039818a8f7a5b4ec39e598fab853ba))
* more workflows ([9f62158](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/9f62158c87a7e1061f8ba242cd98b45517f998d2))
* more workflows ([b341fbd](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/b341fbddab20c508f6b61c1f0bb923159ec41a67))
* **runner:** add self-hosted runner input to reusable workflows ([#62](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/62)) ([4d0e14e](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/4d0e14e72d09212fd5ced751862414fc1cdb8764))
* sonar project properties ([4fe4419](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/4fe4419a1e0ce4c66ea48a01074d4ab7240f00f9))


### Bug Fixes

* add --ignore-scripts to npm install in container-scan-snyk workflow ([#49](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/49)) ([ee9c8ae](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/ee9c8ae2147448d6e1d159334d8462eeb9e835fe))
* address PR review comments (container-build, snyk scan, makefile setup) ([4f92068](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/4f92068ee3fb22ffc6b9daa14710da93d80cbcff))
* avoid deadlock ([ac42cbc](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/ac42cbc8edf806930f8f15ac10ed48d1a71192ac))
* ci ([#20](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/20)) ([7ede088](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/7ede088af370f75a8df760d5de0de19baf736811))
* ci ([#21](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/21)) ([824bd2a](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/824bd2adb82053ac228a57f9628b721957777f7b))
* ci ([#22](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/22)) ([7efb089](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/7efb0896a0680a07df4d5dff7d00ea00d555394f))
* ci ([#24](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/24)) ([f75a40f](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/f75a40f27e9025aa96b6278628fbe069f0bf2843))
* **ci:** add ready_for_review to draft-gate pull_request triggers ([#67](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/67)) ([c03121a](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/c03121a9fee1ad49b92a94bc3e43779f077eaf40))
* **ci:** bootstrap release-please and repin ffreis-workflows-general to v1.9.0 ([#66](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/66)) ([e30a6ef](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/e30a6ef07b9aa3c4fc5d7a68c1a05d08ddf0d9ba))
* **ci:** pin ffreis-workflows-general to v1.7.0 ([#59](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/59)) ([954b118](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/954b118bc2d9ca174ac7f2cf62a7ffbc2ff79d6f))
* concurrency groups, packages:write permission, and devops self-test exemption ([51c851c](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/51c851c344a9891751b959510a44893455382daa))
* concurrency groups, packages:write permission, devops self-test exemption ([7e54f9f](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/7e54f9fe475267f494985c0408e9e74bf21c0fc1))
* **grype:** bump workflows-general SHA to prevent self-scan CVEs ([#43](https://github.com/FelipeFuhr/ffreis-workflows-container/issues/43)) ([bf93d4f](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/bf93d4f32d4ca27c0f94443aa1018b1fc6a6e81b))
* more improvements ([8f3b4f8](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/8f3b4f8f1f293471f603e132a641b2f6b89e0857))
* more improvements ([3ec227d](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/3ec227d42167ac41f7362fa0498850fdda96dcb4))
* use detected runtime consistently, pin Snyk CLI, harden scan exit handling, expand setup checks ([8c2c230](https://github.com/FelipeFuhr/ffreis-workflows-container/commit/8c2c2308ea4b88f2d20a78bbb4e8bfebd8970615))

## Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
