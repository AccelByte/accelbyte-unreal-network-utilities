# Changelog

All notable changes to this project will be documented in this file. See [standard-version](https://github.com/conventional-changelog/standard-version) for commit guidelines.

### [5.1.2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.1.2%0D5.1.1) (2026-12-09)

### [5.1.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.1.1%0D5.1.0) (2026-12-01)


### Bug Fixes

* **p2p:** rebuild libjuice on all 8 platforms so a failed committed pair never stalls nomination (AAX-4187) ([e7d238b](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/e7d238b80b329dc36ad86b2d548f793c889d40ac))
* **p2p:** rebuild libjuice on all 8 platforms with the commit-once, minimum-sample selection fix (AAX-4187) ([0b03b52](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/0b03b523cef8a1800a4470964e80b6ac93a27e2e))
* **p2p:** rebuild libjuice on all 8 platforms with the idle CPU spin fix (AAX-4187) ([f90b624](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/f90b6245497d29fa5d2de4672c01ba66c576fe9b))
* **p2p:** rebuild libjuice on all 8 platforms with the latency selection hotfix (AAX-4187) ([00bdf1a](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/00bdf1a237d08b9080b4951a345a6587a6248195))

## [5.1.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.1.0%0D5.0.8) (2026-09-08)


### Features

* **p2p:** GetConnectionStats C++ API to read selected-path RTT/loss (module -> manager -> ICE) ([e89cd4b](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/e89cd4b78be16b52441620cbd05b6836c4e56605))
* **p2p:** integrate latency/loss-aware selection (patched libjuice) + config flag + RTT/loss telemetry at COMPLETED ([c76c231](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/c76c2316ee1fcd6f7bddaa567d4542c34a8c2ced))


### Bug Fixes

* **p2p:** address code review — gate stats calls on Linux/Mac (unbuilt libs), short-circuit GetConnectionStats when disabled, config-fallback logs, enum-order static_assert, peer id in path-finalized logs ([8b246ef](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/8b246ef2873d1983255ffe58988aceb212e66b3a))
* **p2p:** derive connection type from both local and remote candidates so relayed pairs are not mislabeled ([f455dd5](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/f455dd599d9d6e176fc03db14660ea2cd97358ac))
* **p2p:** gate Linux libjuice to UE5+ so 4.27 stops failing to link GLIBC 2.34 symbols ([1041737](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/104173766b3f73b048972e6caba9e8125fb1a7a1))
* **p2p:** pass ESPMode::ThreadSafe when creating the null ICE connection ([20e96f7](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/20e96f7f46c29733de4bc5135b534b9bc71178fa))
* **p2p:** rebuild Linux libjuice with the patch and un-gate Linux (Mac stays gated pending its rebuild) ([bd3f261](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/bd3f261f1bd8e98cf006f0f6bdca9a935ba87a77))
* **p2p:** rebuild Mac libjuice with the patch and un-gate Mac (all platforms now expose juice_get_selected_stats) ([43ed9e5](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/43ed9e5a42512609d85e8a29b22dcfa9ffb395c2))
* recognize Xbox One platform name XB1 (UE renamed XboxOneGDK) for libjuice link, LIBJUICE define, and uplugin allowlist ([6765535](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/67655354f5543bbadf4682567d7ac6d4b5a10d99))

### [5.0.8](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.8%0D5.0.7) (2026-06-04)


### Documentations

* added introduction doc ([4cb7112](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/4cb71122114a24f165b2314a7696c9b11d4e4728))

### [5.0.7](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.7%0D5.0.6) (2026-04-13)

### [5.0.6](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.6%0D5.0.5) (2026-03-18)

### [5.0.5](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.5%0D5.0.4) (2026-01-26)

### [5.0.4](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.4%0D5.0.3) (2025-12-01)


### Bug Fixes

* increase TURN_MAX_LENGTH value to 256 ([b3aba3d](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/b3aba3d4f8ec8a913fb908d47e1b25378d50f933))

### [5.0.3](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.3%0D5.0.2) (2025-10-07)


### Bug Fixes

* **AccelByteJuice:** avoid storing to temporary pointer ([86c0282](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/86c02827619d57d29f4b9e67a410e6d9b34b9595))
* **AccelByteJuice:** null termination of strncpy ([74e76ea](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/74e76ea9bc349fdb850df036090f66c018078eb9))
* change Strcpy to Strncpy due to compile warnings ([d5d39b4](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/d5d39b4d1d13624153a704e9466e09d4d26fed76))

### [5.0.2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.2%0D5.0.1) (2025-07-21)

### [5.0.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.1%0D5.0.0) (2025-06-20)


### Bug Fixes

* change JsonConverter to AccelByteJsonConverter to prevent crashes when enum values are not found ([1be1a91](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/1be1a9118dfcfa005af6a8478b661fb2d2cfe56f))

## [5.0.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/5.0.0%0D4.4.1) (2025-03-24)


### ⚠ BREAKING CHANGES

* decommissioned ApiClass reference usage in ApiClient

### Bug Fixes

* crash when initiating P2P due to double locking a mutex ([848a2c9](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/848a2c94ce9cbc2a5e6a7b379e23d33346b9856e))


### Refactors

* decommissioned ApiClass reference usage in ApiClient ([e5c4cb5](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/e5c4cb5cd1466facf5e767a58077afdbe89b8fd6))

### [4.4.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.4.1%0D4.4.0) (2025-02-28)


### Refactors

* change ApiClient to use weak pointers ([651bbc0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/651bbc00f299ed65d1421854ced3468a7ed0dc3e))

## [4.4.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.4.0%0D4.3.4) (2024-10-30)


### Features

* **qos:** add flag to not send metric automatically ([62d9a87](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/62d9a875525dce467b245d3a725e07a2f4fa1a12))

### [4.3.4](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.3.4%0D4.3.3) (2024-07-05)


### Bug Fixes

* **turn:** update get closest turn server using the new one and get latencies first before send it to metrics endpoint ([581cbe1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/581cbe1db5c3b28102b35f45a572f566078fe154))

### [4.3.3](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.3.3%0D4.3.2) (2024-05-22)


### Bug Fixes

* change signaling object using smart pointer ([2063ef6](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/2063ef62abb899c7bb5afde122bb979b7706b1b0))

### [4.3.2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.3.2%0D4.3.1) (2024-03-24)


### Bug Fixes

* **setting:** make sure all overriden setting goes to accelbyte config injection as well. ([c5babe0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/c5babe0afff2b6fbd7248d21d15dbdf7d275307a))

### [4.3.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.3.1%0D4.3.0) (2024-03-08)


### Bug Fixes

* linker error in UE4.27 linux ([d608f5c](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/d608f5c0beab6f1388eed9306ba725df99f53893))
* remove all tickers in AccelByteJuice in destructor to avoid crash ([2b37886](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/2b37886b92795031823886c50ee5c085cc9e8864))

## [4.3.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.3.0%0D4.2.7) (2024-01-18)


### Features

* add reconnection support for libjuice agent in case of network switching ([8ca8af2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/8ca8af2a3294ec92635f3f173342eb8ebf84f08a))


### Bug Fixes

* incorrect Ticker Delegate used in AccelByteJuice ([32416f7](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/32416f72b1ae0eb6650222cf1a0ad348c212c3b5))

### [4.2.7](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.7%0D4.2.6) (2023-10-30)


### Bug Fixes

* Incorrect include paths ([0c2adec](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/0c2adec0fa14224db8951f72e17fe68f3bc7b776))

### [4.2.6](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.6%0D4.2.5) (2023-10-12)


### Bug Fixes

* **UE:** allow compilation on UE5.2 ([5e985df](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/5e985df4be4fe7e2124c937ba8ce530118f72bb5))
* **UE:** allow compilation on UE5.2 ([3c901a6](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/3c901a678896c35d488fbf14dbadcb980c372c4e))

### [4.2.5](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.5%0D4.2.4) (2023-09-25)

### [4.2.4](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.4%0D4.2.3) (2023-09-11)


### Bug Fixes

* deprecation warning for IWYU support in Unreal Engine 5.2 ([85a642d](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/85a642d064e6184d850b65b6091d87f6c7473c62))
* error when compiling without libjuice ([cdfcb82](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/cdfcb821aa776af161e14ab4b366192222ee4a3c))

### [4.2.3](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.3%0D4.2.2) (2023-09-08)


### Bug Fixes

* deprecation warning for IWYU support in Unreal Engine 5.2 ([7da7349](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/7da734971cf9a3a1cc820a1a62327d1ee32ef9bb))

### [4.2.2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.2%0D4.2.1) (2023-08-28)


### Bug Fixes

* remove 'using namespace' in public header ([c721b52](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/c721b52a85a7a653e7ab71e5e76cff81c37d157d))

### [4.2.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.1%0D4.2.0) (2023-08-25)


### Bug Fixes

* missing headers on several files using Unreal Engine 5.2 ([c4065c7](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/c4065c7700492929b512506d8fcb2420eb865598))

## [4.2.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.2.0%0D4.1.2) (2023-07-31)


### Features

* redirect readme to docs portal ([8553f72](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/8553f724582ac2c6d14f904a5f51f6324711db7d))


### Bug Fixes

* initialize USTRUCT member to default value ([b7fd976](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/b7fd9767992834a2e5c80b67cb23d937f692f701))

### [4.1.2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.1.2%0D4.1.1) (2023-07-17)


### Bug Fixes

* initialize USTRUCT member to default value ([92ba9bb](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/92ba9bb87f53a12a5ad5ab7cebd02e9cdf8f0f03))

### [4.1.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.1.1%0D4.1.0) (2023-07-03)


### Bug Fixes

* error access TMap from multi thread ([e5ecf46](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/e5ecf46c169f4869f04fddc41134dce9be9ec5cb))

## [4.1.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.1.0%0D4.0.3) (2023-06-19)


### Features

* update TypeHash implementation for IpAddressAccelByte to support Unreal Engine 5.2 ([d3d280c](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/d3d280c254ad3efb6b5128503e1f2858d013ae13))

### [4.0.3](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.0.3%0D4.0.2) (2023-06-14)


### Bug Fixes

* error access TMap from multi thread ([856b0d4](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/856b0d418b57df4cdb4d32323f30106f0e4e41b3))

### [4.0.2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.0.2%0D4.0.1) (2023-06-05)

### [4.0.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.0.1%0D4.0.0) (2023-05-09)


### Bug Fixes

* missing include headers when the project doesn't use shared precompiled headers ([9a5b32f](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/9a5b32f51eeedbba6660c42a5f2743c22086eaf3))

## [4.0.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/4.0.0%0D3.0.0) (2023-04-26)


### ⚠ BREAKING CHANGES

* p2p connection using channel to connect each other now. This will not compatible with previous network utilities. The breaking changes only for client that uses Network Utilities directly.

* chore: remove unused code

* chore: use struct instead of json object

* chore: remove unused code

* chore: update versioning


Approved-by: Rifqi Dewangga
Approved-by: Wijanarko Sukma Pamungkas

* Merged in feature/AR-5427-reactivep2punreal-make-network-m (pull request #41) ([2fc48d4](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/2fc48d4ad04e2e785f41e28fca4f0e42327e66d7)), closes [#41](https://accelbyte.atlassian.net/browse/41)

## [3.0.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/3.0.0%0D2.10.0) (2023-02-28)


### ⚠ BREAKING CHANGES

* EAccelByteP2PConnectionStatus and EAccelBytePeerStatus changed from raw enum tu UENUM() enum class

### Bug Fixes

* enclose EAccelByteP2PConnectionStatus and EAccelBytePeerStatus in namespace and change to enum class ([31fb84f](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/31fb84fa54a84dc87f06779545600524d74ac54c))

## [2.10.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.10.0%0D2.9.0) (2023-02-13)


### Features

* add OnICERequestConnectFinished delegate and deprecate OnICEConnected delegate ([3528266](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/35282664575c3b00d231946480d2c84f316effac))
* check if peer still hosting before initiate connection ([7b78465](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/7b78465fe112695135576350a4c06b5df186af24))

## [2.9.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.9.0%0D2.8.0) (2023-01-30)

## [2.8.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.8.0%0D2.7.0) (2022-12-05)


### Features

* update implementation to support Unreal Engine 5.1 ([b19f1ad](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/b19f1adb5a4daa670774586da26eb0359feb9265))

## [2.7.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.7.0%0D2.6.0) (2022-11-07)


### Features

* implement request credential for turn server auth ([202a293](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/202a29360be33ae171176e35deac10eab9f0c179))


### Bug Fixes

* juice callback flow ([f62510a](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/f62510aa5754cb120950ea55d6a3a4f15fe25ef0))
* juice PS failed name ip resolution ([f27f833](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/f27f83338540e19bed23c25bd6b1a2d78fe6a656))

## [2.6.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.6.0%0D2.5.2) (2022-10-24)


### Features

* implement request credential for turn server auth ([fdce34c](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/fdce34c86f0efe339182146feab4422c3c6d37b7))


### Bug Fixes

* add some missing headers ([2b1dc97](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/2b1dc97b52dcf6729a406b4ddfbd1277cc3984c9))
* so file linked to versioned library ([3d7aa63](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/3d7aa63171d8ab74516d01ded966161e18d2fe22))

### [2.5.2](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.5.2%0D2.5.1) (2022-10-10)

### [2.5.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.5.1%0D2.5.0) (2022-09-30)


### Bug Fixes

* so file linked to versioned library ([24783fa](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/24783fa7507b6281fae8b7cd0d1133cd2d6ff7e5))

## [2.5.0](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.5.0%0D2.4.1) (2022-09-27)


### Features

* add OnRTCClosed delegate bringback from eville ([1e2bbd6](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/commits/1e2bbd600d0aa89284116b3c9560dd80184b2f22))

### [2.4.1](https://bitbucket.org/accelbyte/justice-ue4-network-utilities-plugin/branches/compare/2.4.1%0D2.4.0) (2022-09-12)
