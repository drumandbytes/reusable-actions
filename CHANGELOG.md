# Changelog

## [1.22.5](https://github.com/drumandbytes/reusable-actions/compare/v1.22.4...v1.22.5) (2026-12-26)


### Bug Fixes

* **deps:** bump the actions group with 2 updates ([f63de5c](https://github.com/drumandbytes/reusable-actions/commit/f63de5cd4b5f984a935d3f2c25a1779bea90be02))

## [1.22.4](https://github.com/drumandbytes/reusable-actions/compare/v1.22.3...v1.22.4) (2026-12-25)


### Bug Fixes

* cap the self-hosted build cache at 10 GB ([741b33e](https://github.com/drumandbytes/reusable-actions/commit/741b33e8e6e3ecc682b654132c892d371049e1fa))
* clean up Docker after image scans only ([a2dba77](https://github.com/drumandbytes/reusable-actions/commit/a2dba777f529b19ac8abc15b16a2719f3e02b1ff))
* shorten job timeouts from 60 minutes ([59887d4](https://github.com/drumandbytes/reusable-actions/commit/59887d407c62b0434fa7249d90eeb696a725d061))

## [1.22.3](https://github.com/drumandbytes/reusable-actions/compare/v1.22.2...v1.22.3) (2026-12-19)


### Bug Fixes

* **deps:** bump googleapis/release-please-action ([d23b266](https://github.com/drumandbytes/reusable-actions/commit/d23b2661b0b2046ce0da2d9751aec9eef5a7f2d9))

## [1.22.2](https://github.com/drumandbytes/reusable-actions/compare/v1.22.1...v1.22.2) (2026-12-17)


### Bug Fixes

* **indexnow:** send the request body on stdin instead of as an argument ([2bc689c](https://github.com/drumandbytes/reusable-actions/commit/2bc689c6a6e026ba904495318fb51902e54434ff))

## [1.22.1](https://github.com/drumandbytes/reusable-actions/compare/v1.22.0...v1.22.1) (2026-12-05)


### Bug Fixes

* **auto-merge:** default merge-method to rebase ([25ec282](https://github.com/drumandbytes/reusable-actions/commit/25ec2825da419f18bf41b0aa8c0590463c992066))
* **deps:** bump zizmorcore/zizmor-action ([ab35c79](https://github.com/drumandbytes/reusable-actions/commit/ab35c79acaacca863de56d7dadcecc4876f470c5))

## [1.22.0](https://github.com/drumandbytes/reusable-actions/compare/v1.21.0...v1.22.0) (2026-12-03)


### Features

* default Node.js version 26 (LTS) ([#81](https://github.com/drumandbytes/reusable-actions/issues/81)) ([17f66a7](https://github.com/drumandbytes/reusable-actions/commit/17f66a74f803651c84876960fa1e7c478743377b))

## [1.21.0](https://github.com/drumandbytes/reusable-actions/compare/v1.20.6...v1.21.0) (2026-12-03)


### Features

* **docker-publish:** build a second image in the same job ([#79](https://github.com/drumandbytes/reusable-actions/issues/79)) ([eba38cc](https://github.com/drumandbytes/reusable-actions/commit/eba38cc1793d0c08622d7dffac7f8a339ee8127d))

## [1.20.6](https://github.com/drumandbytes/reusable-actions/compare/v1.20.5...v1.20.6) (2026-12-03)


### Bug Fixes

* **zizmor:** empty stale submodule directories before the audit ([#77](https://github.com/drumandbytes/reusable-actions/issues/77)) ([7ec5a2a](https://github.com/drumandbytes/reusable-actions/commit/7ec5a2aa840a0abb836017a851435ffacbe13711))

## [1.20.5](https://github.com/drumandbytes/reusable-actions/compare/v1.20.4...v1.20.5) (2026-11-28)


### Bug Fixes

* **deps:** bump actions/create-github-app-token ([#75](https://github.com/drumandbytes/reusable-actions/issues/75)) ([1cae63c](https://github.com/drumandbytes/reusable-actions/commit/1cae63c38e52d82490a10b84990d083f05649056))

## [1.20.4](https://github.com/drumandbytes/reusable-actions/compare/v1.20.3...v1.20.4) (2026-11-14)


### Bug Fixes

* **deps:** bump the actions group with 3 updates ([#73](https://github.com/drumandbytes/reusable-actions/issues/73)) ([7065918](https://github.com/drumandbytes/reusable-actions/commit/7065918a1ef001a16e924618f1888996d6436f0e))

## [1.20.3](https://github.com/drumandbytes/reusable-actions/compare/v1.20.2...v1.20.3) (2026-11-08)


### Performance Improvements

* faster docker-publish and security-scan on self-hosted runners ([#70](https://github.com/drumandbytes/reusable-actions/issues/70)) ([17fda40](https://github.com/drumandbytes/reusable-actions/commit/17fda405962bd26c51a9c0f4cb68a9eb9435f242))

## [1.20.2](https://github.com/drumandbytes/reusable-actions/compare/v1.20.1...v1.20.2) (2026-10-31)


### Bug Fixes

* **deps:** bump the actions group with 2 updates ([#67](https://github.com/drumandbytes/reusable-actions/issues/67)) ([28a208a](https://github.com/drumandbytes/reusable-actions/commit/28a208a75d1fcfda2f0497b881cb36d5e326ae35))

## [1.20.1](https://github.com/drumandbytes/reusable-actions/compare/v1.20.0...v1.20.1) (2026-10-24)


### Bug Fixes

* **deps:** bump the actions group with 2 updates ([#65](https://github.com/drumandbytes/reusable-actions/issues/65)) ([35f18e6](https://github.com/drumandbytes/reusable-actions/commit/35f18e69c0b9d3572f976b8d4419ee3f7b88f4a5))

## [1.20.0](https://github.com/drumandbytes/reusable-actions/compare/v1.19.0...v1.20.0) (2026-10-04)


### Features

* **docker-publish:** support self-hosted runners, private repos and build-only runs ([#63](https://github.com/drumandbytes/reusable-actions/issues/63)) ([9a103ff](https://github.com/drumandbytes/reusable-actions/commit/9a103ff9c670ab1ec0e99d8422e2625c0c54ddef))

## [1.19.0](https://github.com/drumandbytes/reusable-actions/compare/v1.18.1...v1.19.0) (2026-10-04)


### Features

* add docker-publish reusable workflow ([#61](https://github.com/drumandbytes/reusable-actions/issues/61)) ([2c4863a](https://github.com/drumandbytes/reusable-actions/commit/2c4863a7cd753fddc848a4a8f944d36a31f55c3e))

## [1.18.1](https://github.com/drumandbytes/reusable-actions/compare/v1.18.0...v1.18.1) (2026-10-03)


### Bug Fixes

* **deps:** bump cloudflare/wrangler-action ([#57](https://github.com/drumandbytes/reusable-actions/issues/57)) ([9556f5d](https://github.com/drumandbytes/reusable-actions/commit/9556f5d648f317c83ed2060bf2ed6ba31c48c1e7))

## [1.18.0](https://github.com/drumandbytes/reusable-actions/compare/v1.17.2...v1.18.0) (2026-09-24)


### Features

* **indexnow:** read the sitemap from a build artifact ([#53](https://github.com/drumandbytes/reusable-actions/issues/53)) ([4bf9d0b](https://github.com/drumandbytes/reusable-actions/commit/4bf9d0b8798d7e16bc3111d923046c190b51984c))

## [1.17.2](https://github.com/drumandbytes/reusable-actions/compare/v1.17.1...v1.17.2) (2026-09-24)


### Performance Improvements

* **security-scan:** keep the Docker layer cache on self-hosted runners ([#51](https://github.com/drumandbytes/reusable-actions/issues/51)) ([0886020](https://github.com/drumandbytes/reusable-actions/commit/088602066edf49b2e037275b0309d4a86193816b))

## [1.17.1](https://github.com/drumandbytes/reusable-actions/compare/v1.17.0...v1.17.1) (2026-09-24)


### Miscellaneous Chores

* release 1.17.1 ([#48](https://github.com/drumandbytes/reusable-actions/issues/48)) ([4d09980](https://github.com/drumandbytes/reusable-actions/commit/4d099805fd73e8c3c99f6dd40e903d37d86b9ca8))

## [1.17.0](https://github.com/drumandbytes/reusable-actions/compare/v1.16.2...v1.17.0) (2026-09-24)


### Features

* reusable zizmor workflow for auditing callers' workflows ([#45](https://github.com/drumandbytes/reusable-actions/issues/45)) ([4b33bc1](https://github.com/drumandbytes/reusable-actions/commit/4b33bc1048f0450555ab2913d79269cf0d775396))

## [1.16.2](https://github.com/drumandbytes/reusable-actions/compare/v1.16.1...v1.16.2) (2026-09-24)


### Performance Improvements

* **security-scan:** keep the Trivy DB between runs on self-hosted runners ([#43](https://github.com/drumandbytes/reusable-actions/issues/43)) ([149b476](https://github.com/drumandbytes/reusable-actions/commit/149b47650fd9a4de66c1d5aa4e104bac597eda56))

## [1.16.1](https://github.com/drumandbytes/reusable-actions/compare/v1.16.0...v1.16.1) (2026-09-24)


### Performance Improvements

* skip the Actions npm cache on self-hosted runners ([#41](https://github.com/drumandbytes/reusable-actions/issues/41)) ([d9340fc](https://github.com/drumandbytes/reusable-actions/commit/d9340fcdbff5d7834f4bd524237869260bd20168))

## [1.16.0](https://github.com/drumandbytes/reusable-actions/compare/v1.15.2...v1.16.0) (2026-09-24)


### Features

* self-test the workflows, share the node lookup, fix silent failures ([#39](https://github.com/drumandbytes/reusable-actions/issues/39)) ([c63dc27](https://github.com/drumandbytes/reusable-actions/commit/c63dc27986186203d02ab9e6a35fac74de7bc1be))

## [1.15.2](https://github.com/drumandbytes/reusable-actions/compare/v1.15.1...v1.15.2) (2026-09-24)


### Bug Fixes

* **release-please:** scope the app token to what release-please needs ([#37](https://github.com/drumandbytes/reusable-actions/issues/37)) ([36d96cc](https://github.com/drumandbytes/reusable-actions/commit/36d96cc91010288bed9f5c1426d6122955dc5f90))

## [1.15.1](https://github.com/drumandbytes/reusable-actions/compare/v1.15.0...v1.15.1) (2026-09-24)


### Bug Fixes

* **deps:** bump pnpm/action-setup in the actions group ([#35](https://github.com/drumandbytes/reusable-actions/issues/35)) ([db9feeb](https://github.com/drumandbytes/reusable-actions/commit/db9feeb958e71c37c49dc360d87f1c4c6e4df2c8))

## [1.15.0](https://github.com/drumandbytes/reusable-actions/compare/v1.14.0...v1.15.0) (2026-09-24)


### Features

* harden, fix and speed up the reusable workflows ([#33](https://github.com/drumandbytes/reusable-actions/issues/33)) ([37b592e](https://github.com/drumandbytes/reusable-actions/commit/37b592ee42f623bb31f19dfddcc3748a4f5ebad7))

## [1.14.0](https://github.com/drumandbytes/reusable-actions/compare/v1.13.2...v1.14.0) (2026-09-20)


### Features

* parameterize runner for self-hosted migration ([#30](https://github.com/drumandbytes/reusable-actions/issues/30)) ([c274846](https://github.com/drumandbytes/reusable-actions/commit/c27484659c2ad9fe0039627b53622abb312c1cff))

## [1.13.2](https://github.com/drumandbytes/reusable-actions/compare/v1.13.1...v1.13.2) (2026-09-20)


### Bug Fixes

* stop path-filtering the workflow that hosts the required-check gate ([#28](https://github.com/drumandbytes/reusable-actions/issues/28)) ([809f84e](https://github.com/drumandbytes/reusable-actions/commit/809f84e032bd19a400883db70133e2f5233dc0b3))

## [1.13.1](https://github.com/drumandbytes/reusable-actions/compare/v1.13.0...v1.13.1) (2026-09-19)


### Bug Fixes

* retry the sitemap fetch, it races deploy propagation ([#25](https://github.com/drumandbytes/reusable-actions/issues/25)) ([b8ebd91](https://github.com/drumandbytes/reusable-actions/commit/b8ebd9174d2872a0cbad9be2ae0f13021428702f))

## [1.13.0](https://github.com/drumandbytes/reusable-actions/compare/v1.12.1...v1.13.0) (2026-09-19)


### Features

* add reusable IndexNow submission workflow ([#23](https://github.com/drumandbytes/reusable-actions/issues/23)) ([a006d92](https://github.com/drumandbytes/reusable-actions/commit/a006d920d271e9eb83d11d8e5eea86fc1254a1e0))

## [1.12.1](https://github.com/drumandbytes/reusable-actions/compare/v1.12.0...v1.12.1) (2026-09-19)


### Bug Fixes

* **deps:** bump the actions group with 2 updates ([#20](https://github.com/drumandbytes/reusable-actions/issues/20)) ([dc34cb0](https://github.com/drumandbytes/reusable-actions/commit/dc34cb0ad7aee7d22931689d3222207093b5fe76))

## [1.12.0](https://github.com/drumandbytes/reusable-actions/compare/v1.11.1...v1.12.0) (2026-09-07)


### Features

* read the node version from mise.toml when a caller has one ([#19](https://github.com/drumandbytes/reusable-actions/issues/19)) ([964034c](https://github.com/drumandbytes/reusable-actions/commit/964034c6c420f7e5e3437b10884369fd99dcd626))


### Bug Fixes

* **ci:** opt this repo's own auto-merge caller into use-app-token-for-merge ([1e55f7c](https://github.com/drumandbytes/reusable-actions/commit/1e55f7cf0c274c5304b18343bdd68534df4839c4))

## [1.11.1](https://github.com/drumandbytes/reusable-actions/compare/v1.11.0...v1.11.1) (2026-09-06)


### Bug Fixes

* **auto-merge:** optional app-token merge, so release-please PRs actually cascade ([#16](https://github.com/drumandbytes/reusable-actions/issues/16)) ([98d8f50](https://github.com/drumandbytes/reusable-actions/commit/98d8f50cbd5394b7e799caec20f9f07fb75ff7a5))

## [1.11.0](https://github.com/drumandbytes/reusable-actions/compare/v1.10.2...v1.11.0) (2026-09-04)


### Features

* **ci:** auto-merge patch-level release-please PRs only ([#14](https://github.com/drumandbytes/reusable-actions/issues/14)) ([0dfb2a0](https://github.com/drumandbytes/reusable-actions/commit/0dfb2a0a4c84e4ce436fa336746fed3a20a1724d))
* **ci:** turn release-please.yml into a reusable workflow ([#13](https://github.com/drumandbytes/reusable-actions/issues/13)) ([d3157d5](https://github.com/drumandbytes/reusable-actions/commit/d3157d5f56af411d8324cea372e7c07f26a2694f))

## [1.10.2](https://github.com/drumandbytes/reusable-actions/compare/v1.10.1...v1.10.2) (2026-09-04)


### Bug Fixes

* **ci:** use v5 bare output names for the tag-move step ([#9](https://github.com/drumandbytes/reusable-actions/issues/9)) ([2664908](https://github.com/drumandbytes/reusable-actions/commit/2664908647f2deee4aa2bb1ba4dc4243151040bd))

## [1.10.1](https://github.com/drumandbytes/reusable-actions/compare/v1.10.0...v1.10.1) (2026-09-04)


### Bug Fixes

* **deps:** bump the actions group with 2 updates ([#7](https://github.com/drumandbytes/reusable-actions/issues/7)) ([da52146](https://github.com/drumandbytes/reusable-actions/commit/da5214632e1b29a8fadf0260566a4c9b801a5d9f))
