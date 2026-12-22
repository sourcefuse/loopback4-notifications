## Release [v12.1.0](https://github.com/sourcefuse/loopback4-notifications/compare/v12.0.0..v12.1.0) December 22, 2026
Welcome to the December 22, 2026 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/335) :- [feat(deps): move to loopback 8 ](https://github.com/sourcefuse/loopback4-notifications/commit/23f966458e244a22b39c3cb00395890bb2a49d0b) was commited on December 21, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - Bump the LoopBack runtime dependencies to the LoopBack 8 line:
      
      - @loopback/core ^8.0.0, @loopback/boot ^9.0.0, @loopback/context ^9.0.0 and
      
      - @loopback/rest ^16.0.0.
      
      - LoopBack 8 packages still declare peer @loopback/core ^7 and peer
      
      - @loopback/repository ^8, so the dev tree overrides @loopback/core to the direct
      
      - dependency and @loopback/repository to ^9.0.0 to keep a single copy of each.
      
      - GH-335
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v12.0.0](https://github.com/sourcefuse/loopback4-notifications/compare/v11.0.1..v12.0.0) December 14, 2026
Welcome to the December 14, 2026 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/332) :- [chore(deps)!: compile with typescript 7 and support node 26 ](https://github.com/sourcefuse/loopback4-notifications/commit/10a2d8aa20f69780a7be9788d96ca70ad2d789fd) was commited on December 8, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * chore(deps): compile with typescript 7 and support node 26
      
      - move dev tooling to @loopback/build 13 with typescript 7 (@typescript/native). 
      
      - typescript is aliased to the typescript 6 api for eslint and editors. pin
      
      - typescript-eslint to ~8.72.2 and move @types/node to 22. add explicit return
      
      - types in the fcm provider for TS2883. add socket.io-client to tsconfig types. 
      
      - rewrite the twilio &amp;&amp; expressions as if statements. no behaviour change.
      
      - add node 26 to engines (22 || 24 || 26) and the ci matrix. runtime stays on
      
      - loopback 7.
      
      - add src/release_notes/ to .eslintignore, since typescript-eslint fails to parse
      
      - js files outside the ts project.
      
      - GH-332
      
      - BREAKING CHANGE: Yes
      
      - * fix(deps): fix trivy
      
      - relock with npm audit fix and bump the undici override from 7.29.0 to 7.30.5. 
      
      - this clears the high and critical trivy findings in body-parser,
      
      - brace-expansion, cross-spawn, fast-uri, handlebars, js-yaml, proxy-addr,
      
      - msgpack5 and undici. the lockfile is generated with npm 10 so npm ci works on
      
      - npm 10 and 11.
      
      - GH-332
      
  
  - [](https://github.com/sourcefuse/loopback4-notifications/issues/302) :- [fix(ci-cd): bump github actions to node 24 runtimes ](https://github.com/sourcefuse/loopback4-notifications/commit/330b9641571a76d92de1fd56d961c308ceae3c7b) was commited on August 19, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - * fix(ci-cd): bump github actions to node 24 runtimes
      
      - Clears the &#34;Node.js 20 is deprecated&#34; GitHub Actions annotation by moving every
      
      - first-party action pin to a major whose action.yml declares using: node24.
      
      - * main.yaml: actions/checkout v4 -&gt; v5, actions/setup-node v4 -&gt; v5
      
      - * release.yaml: actions/checkout v4 -&gt; v5, actions/setup-node v4 -&gt; v5,
      
      -  node-version 22 -&gt; 24 (also drops the stale UPDATED to v4 comment)
      
      - * sync-docs.yaml: both actions/checkout pins v4 -&gt; v5
      
      - * trivy.yaml: actions/checkout v4 -&gt; v5
      
      - * main.yaml test matrix [22, 24] left unchanged so Node 22 coverage is kept
      
      - * aquasecurity/trivy-action left SHA-pinned and untouched
      
      - GH-302
      
      - * fix(deps): fix trivy
      
      - Regenerate package-lock.json from scratch and apply npm audit fix to clear 
      
      - vulnerabilities reported by the Trivy scan.
      
      - GH-302
      
      - * fix(deps): sync package-lock for npm ci
      
      - Regenerate the lockfile so nested @types/node entries required by
      
      - @loopback/build are present. npm ci rejected the previous lock as out of sync
      
      - with package.json. Verified with npm ci under npm 10 and 11.
      
      - GH-302
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v11.0.1](https://github.com/sourcefuse/loopback4-notifications/compare/v11.0.0..v11.0.1) August 11, 2026
Welcome to the August 11, 2026 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/295) :- [chore(deps): upgrade undici fixing five security advisories ](https://github.com/sourcefuse/loopback4-notifications/commit/e429a1d2d92c5cd098971babd60d0f9b6b125d5e) was commited on August 11, 2026 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
      - upgrade undici fixing five security advisories
      
      - GH-295
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.1.0](https://github.com/sourcefuse/loopback4-notifications/compare/v10.0.0..v10.1.0) April 21, 2026
Welcome to the April 21, 2026 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/) :- [chore(deps): upgrade project dependencies to latest versions ](https://github.com/sourcefuse/loopback4-notifications/commit/2db445b3181cc684a59f689d8300eefe017f2cf5) was commited on April 21, 2026 by [Sourav](mailto:sourav.kashyap@sourcefuse.com)
    
      - * chore(deps): upgrade project dependencies to latest versions
      
      - upgrade project dependencies to latest versions
      
      - GH-271
      
      - * fix(ci): pin trivy-action to immutable commit SHA for supply-chain safety
      
      - Agent-Logs-Url:
      
      - https://github.com/sourcefuse/loopback4-notifications/sessions/7524a630-bf35-486e-a73e-1541c2fe1e82
      
      - Co-authored-by: rohit-sourcefuse
      
      - &lt;16935898+rohit-sourcefuse@users.noreply.github.com&gt;
      
      - * fix(ci): correct trivy-action commit SHA to valid v0.35.0 SHA
      
      - Agent-Logs-Url:
      
      - https://github.com/sourcefuse/loopback4-notifications/sessions/e04a6e1d-b349-40c1-aa8f-15cd0f16fb4b
      
      - Co-authored-by: rohit-sourcefuse
      
      - &lt;16935898+rohit-sourcefuse@users.noreply.github.com&gt;
      
      - * chore(deps): upgraded to latest dependencies, comment resolved
      
      - * Update main.yaml
      
      - * chore(cic-d): Change npm install to npm ci in release workflow
      
      - ---------
      
      - Co-authored-by: copilot-swe-agent[bot]
      
      - &lt;198982749+Copilot@users.noreply.github.com&gt; Co-authored-by: rohit-sourcefuse
      
      - &lt;16935898+rohit-sourcefuse@users.noreply.github.com&gt; Co-authored-by: Vinay
      
      - Gupta &lt;vinay.gupta@sourcefuse.com&gt; Co-authored-by: yeshamavani
      
      - &lt;83634146+yeshamavani@users.noreply.github.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-notifications/issues/) :- [refactor(chore): fix audit vulnerability ](https://github.com/sourcefuse/loopback4-notifications/commit/1c661f49f3de97c39e6cd3efe64fd370ccc3ad17) was commited on December 16, 2025 by [Piyush Singh Gaur](mailto:piyush.singh@sourcefuse.com)
    
  
  - [](https://github.com/sourcefuse/loopback4-notifications/issues/244) :- [chore(ci-cd): trusted publisher using oidc ](https://github.com/sourcefuse/loopback4-notifications/commit/2be6b5f6ad38401fe4e134380698f1aded2d38f6) was commited on October 27, 2025 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - update package json and workflow
      
      - GH-244
      
  
  - [](https://github.com/sourcefuse/loopback4-notifications/issues/) :- [feat(ci-cd): add trivy scan ](https://github.com/sourcefuse/loopback4-notifications/commit/8bea38faeb13f38d4b2ea0f5710e9d73b395458d) was commited on October 27, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - add trivy scan and fix sonarqube issues
      
      - GH-239
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt; 
      
      - Co-authored-by: yeshamavani &lt;83634146+yeshamavani@users.noreply.github.com&gt;
      
  
  - [](https://github.com/sourcefuse/loopback4-notifications/issues/241) :- [refactor(chore): fix audit vulnerability ](https://github.com/sourcefuse/loopback4-notifications/commit/7490e069894e3fbedd96e96ca36befd6a800b307) was commited on October 27, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - fix audit vulnerability
      
      - GH-241
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v10.0.0](https://github.com/sourcefuse/loopback4-notifications/compare/v9.0.1..v10.0.0) September 8, 2025
Welcome to the September 8, 2025 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/) :- [refactor(chore): node and loopback packages version upgrade ](https://github.com/sourcefuse/loopback4-notifications/commit/2a32126deff1f040057f46ae9b02332961f34cbc) was commited on September 8, 2025 by [Vaibhav Bhalla](mailto:vaibhav.bhalla@sourcefuse.com)
    
      - node and loopback packages version upgrade
      
      - BREAKING CHANGE: yes
      
      - GH-237
      
      - Co-authored-by: Vaibhav  Bhalla &lt;vaibhav.bhalla@SFSupports-MacBook-Air.local&gt;
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.1](https://github.com/sourcefuse/loopback4-notifications/compare/v9.0.0..v9.0.1) December 13, 2024
Welcome to the December 13, 2024 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/) :- [chore(deps): version update ](https://github.com/sourcefuse/loopback4-notifications/commit/9e6b399a9192e43c47b8cfde29da63b2e3c05e76) was commited on December 13, 2024 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - version update
      
      -  gh-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v9.0.0](https://github.com/sourcefuse/loopback4-notifications/compare/v8.1.0..v9.0.0) December 9, 2024
Welcome to the December 9, 2024 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [Android and iOS Push Notification payload using pnGcm and pnApns has been deprecated after June 2024. Need to update the payload to use pn_fcm and pn_apns](https://github.com/sourcefuse/loopback4-notifications/issues/211) :- [feat(provider): previous change was breaking ](https://github.com/sourcefuse/loopback4-notifications/commit/34656ce511f38b1210180d087ff99cbdaca3356c) was commited on December 9, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - commit for major version bump
      
      -  BREAKING CHANGE:
      
      - yes
      
      -  GH-211
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.0.3](https://github.com/sourcefuse/loopback4-notifications/compare/v8.0.2..v8.0.3) June 4, 2024
Welcome to the June 4, 2024 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback version updates](https://github.com/sourcefuse/loopback4-notifications/issues/191) :- [chore(deps): loopback version updates ](https://github.com/sourcefuse/loopback4-notifications/commit/ec31b58229f9ba8fac3e099f5698f4b06fa28eec) was commited on June 4, 2024 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version updates
      
      -  GH-191
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v8.0.2](https://github.com/sourcefuse/loopback4-notifications/compare/v8.0.1..v8.0.2) May 16, 2024
Welcome to the May 16, 2024 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [Version bump](https://github.com/sourcefuse/loopback4-notifications/issues/189) :- [fix(ci-cd): version bump for release ](https://github.com/sourcefuse/loopback4-notifications/commit/e4bcca377802b5ed7230c9419f151ccdfce10b8a) was commited on May 16, 2024 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - dummy commit
      
      -  GH-189
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v6.0.1](https://github.com/sourcefuse/loopback4-notifications/compare/v6.0.0..v6.0.1) July 14, 2023
Welcome to the July 14, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/0) :- [](https://github.com/sourcefuse/loopback4-notifications/commit/cb3dd91387e5e84891e021aea3bf189253b7c3dd) was commited on July 14, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - Closes #133
      
      - GH-0
      
  
  - [Add ARC Branding in README](https://github.com/sourcefuse/loopback4-notifications/issues/137) :- [docs(chore): add arc branding ](https://github.com/sourcefuse/loopback4-notifications/commit/6a43c5d6afca11d2f6ce8c295394012c0ff94aab) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - add arc branding
      
      -  GH-137
      
  
  - [Loopback version update](https://github.com/sourcefuse/loopback4-notifications/issues/126) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-notifications/commit/ba011138a55bdb01f56cf8517af8454c858620ba) was commited on July 14, 2023 by [Surbhi](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-126
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.2.2](https://github.com/sourcefuse/loopback4-notifications/compare/v5.2.1..v5.2.2) April 25, 2023
Welcome to the April 25, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [Loopback version update](https://github.com/sourcefuse/loopback4-notifications/issues/126) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-notifications/commit/bdd4d669e6858395bb27eaeb35ae2fd843b172f7) was commited on April 25, 2023 by [RaghavaroraSF](mailto:97958393+RaghavaroraSF@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-126
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.2.1](https://github.com/sourcefuse/loopback4-notifications/compare/v5.2.0..v5.2.1) April 24, 2023
Welcome to the April 24, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [Incorrect package used in documentation](https://github.com/sourcefuse/loopback4-notifications/issues/81) :- [fix(docs): typo and link formatting fix ](https://github.com/sourcefuse/loopback4-notifications/commit/aa831f831613e993918b7d0e7c934f1c94c5d525) was commited on April 7, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - of package name used in examples
      
      -  GH-81
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.2.1](https://github.com/sourcefuse/loopback4-notifications/compare/v5.2.0..v5.2.1) April 7, 2023
Welcome to the April 7, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [Incorrect package used in documentation](https://github.com/sourcefuse/loopback4-notifications/issues/81) :- [fix(docs): typo and link formatting fix ](https://github.com/sourcefuse/loopback4-notifications/commit/aa831f831613e993918b7d0e7c934f1c94c5d525) was commited on April 7, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - of package name used in examples
      
      -  GH-81
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.2.0](https://github.com/sourcefuse/loopback4-notifications/compare/v5.1.2..v5.2.0) March 14, 2023
Welcome to the March 14, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [loopback4-notifications: fixing mock-sdk in unit test](https://github.com/sourcefuse/loopback4-notifications/issues/120) :- [chore(deps): lint fixes \&amp; fixing mock-sdk in unit test ](https://github.com/sourcefuse/loopback4-notifications/commit/eb4676b1f34c4eaaded7e23c3dc9d13ed80baefe) was commited on March 14, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - lint fixes \&amp; fixing mock-sdk in unit test
      
      -  GH-120
      
  
  - [ loopback version update ](https://github.com/sourcefuse/loopback4-notifications/issues/118) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-notifications/commit/4243224dc8d17df85c3025c68c174b83edcadd2f) was commited on March 13, 2023 by [Gautam Agarwal](mailto:108651274+gautam23-sf@users.noreply.github.com)
    
      - loopback version update
      
      -  GH-118
      
  
  - [](https://github.com/sourcefuse/loopback4-notifications/issues/) :- [feat(provider): send notifications/messages to whatsapp or as text SMS using Twilio ](https://github.com/sourcefuse/loopback4-notifications/commit/f9d979992ae9ab2951a0a77bb94e281c2378b1af) was commited on March 10, 2023 by [sadarunnisa-sf](mailto:109595269+sadarunnisa-sf@users.noreply.github.com)
    
      - * feat(provider): send notifications/messages to whatsapp or as text SMS using
      
      - TWILIO(#88)
      
      -  GH-88
      
      - * feat(provider): send notifications/messages to whatsapp or as text SMS using
      
      - TWILIO #88
      
      -  GH-88
      
      - * send notifications/messages to whatsapp or as text SMS using Twilio
      
      - * send notifications/messages to whatsapp or as text SMS using Twilio
      
      - * send notifications/messages to whatsapp or as text SMS using Twilio
      
      - * send notifications/messages to whatsapp or as text SMS using Twilio
      
      - * send notifications/messages to whatsapp or as text SMS using Twilio
      
      - * send notifications/messages to whatsapp or as text SMS using Twilio
      
  
  - [Stale Bot missing in the repository ](https://github.com/sourcefuse/loopback4-notifications/issues/116) :- [chore(chore): add github stale bot ](https://github.com/sourcefuse/loopback4-notifications/commit/6f035a6999d222f2e65ce8f66f51c0e603f66f7e) was commited on February 27, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Added stale.yml file to configure stale options
      
      -  GH-116
      
  
  - [FCM and APNS usage missing in readme](https://github.com/sourcefuse/loopback4-notifications/issues/114) :- [docs(provider): add fcm and apns usage instructions ](https://github.com/sourcefuse/loopback4-notifications/commit/a1e07348f214eeb3fbe200e94310d7e45e2aa7d2) was commited on February 21, 2023 by [Shubham P](mailto:shubham.prajapat@sourcefuse.com)
    
      - refactored readme.md with grammer and formatting change
      
      - added the usage details for firebase
      
      - cloud messaging (fcm) and apple push
      
      - notifications (apns)
      
      -  GH-114
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.1.2](https://github.com/sourcefuse/loopback4-notifications/compare/v5.1.1..v5.1.2) February 20, 2023
Welcome to the February 20, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [Correct the changelog Format](https://github.com/sourcefuse/loopback4-notifications/issues/112) :- [fix(chore): correct the changelog format ](https://github.com/sourcefuse/loopback4-notifications/commit/d88787dfcd3b55d4d547d36449b39b20fcff9190) was commited on February 20, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - now issue description will be visible
      
      -  GH-112
      
  
  - [Package Update - loopback4-notifications](https://github.com/sourcefuse/loopback4-notifications/issues/109) :- [fix(chore): remove all current vilnenrability of loopback4-notifications ](https://github.com/sourcefuse/loopback4-notifications/commit/4ee18e991cbd2fccf544057ed436c7fef4fb6970) was commited on February 20, 2023 by [Sunny Tyagi](mailto:107617248+Tyagi-Sunny@users.noreply.github.com)
    
      - remove all current vilnenrability of loopback4-notifications
      
      -  GH-109
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.1.1](https://github.com/sourcefuse/loopback4-notifications/compare/v5.1.0..v5.1.1) January 15, 2023
Welcome to the January 15, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/) :- [](https://github.com/sourcefuse/loopback4-notifications/commit/c349d904ce8347ed9eb242ef9eda95ef0098a7d3) was commited on January 15, 2023 by [Samarpan  Bhattacharya](mailto:samarpan.bhattacharya@Samarpans-MacBook-Air.local)
    
      - @parse/node-apn was a dependency but its an optional feature. So its moved as a
      
      - dev dependency and exported as optional providers.
      
      - gh-0
      
  
Clink on the above links to understand the changes in detail.
  ___

## Release [v5.1.0](https://github.com/sourcefuse/loopback4-notifications/compare/v5.0.3..v5.1.0) January 11, 2023
Welcome to the January 11, 2023 release of loopback4-notifications. There are many updates in this version that we hope you will like, the key highlights include:

  - [](https://github.com/sourcefuse/loopback4-notifications/issues/-105) :- [feat(chore): generate detailed and informative changelog ](https://github.com/sourcefuse/loopback4-notifications/commit/c6bfb98e3b41d34146d3f3b6c1e979582e468c6a) was commited on January 11, 2023 by [yeshamavani](mailto:83634146+yeshamavani@users.noreply.github.com)
    
      - Using Customizable npm package to generate changelog
      
      -  GH-105
      
  
  - [](https://github.com/sourcefuse/loopback4-notifications/issues/-103) :- [chore(deps): loopback version update ](https://github.com/sourcefuse/loopback4-notifications/commit/8d0736e4a07f06729e65cc982226c9c5a11b4530) was commited on January 11, 2023 by [Surbhi Sharma](mailto:98279679+Surbhi-sharma1@users.noreply.github.com)
    
      - Updated version of the lb4 dependencies to the latest.
      
      -  GH-103
      
  
Clink on the above links to understand the changes in detail.
  ___

## [5.0.3](https://github.com/sourcefuse/loopback4-notifications/compare/v5.0.2...v5.0.3) (2022-12-02)

## [5.0.2](https://github.com/sourcefuse/loopback4-notifications/compare/v5.0.1...v5.0.2) (2022-10-31)

## [5.0.1](https://github.com/sourcefuse/loopback4-notifications/compare/v5.0.0...v5.0.1) (2022-09-09)

# [5.0.0](https://github.com/sourcefuse/loopback4-notifications/compare/v4.0.1...v5.0.0) (2022-07-18)


### Bug Fixes

* **deps:** replace vulnerable node-apn ([#87](https://github.com/sourcefuse/loopback4-notifications/issues/87)) ([e0bddab](https://github.com/sourcefuse/loopback4-notifications/commit/e0bddab344b9bc681b5c30eeaba31e4ca94ed107)), closes [#83](https://github.com/sourcefuse/loopback4-notifications/issues/83)


### BREAKING CHANGES

* **deps:** replace vulnerable node-apn

## [4.0.1](https://github.com/sourcefuse/loopback4-notifications/compare/v4.0.0...v4.0.1) (2022-07-08)


### Bug Fixes

* **provider:** payloadtype path in pubnub provider ([#79](https://github.com/sourcefuse/loopback4-notifications/issues/79)) ([7c4f04a](https://github.com/sourcefuse/loopback4-notifications/commit/7c4f04a750a4b0de276de313e75cb414e5955ea4)), closes [#0](https://github.com/sourcefuse/loopback4-notifications/issues/0)

# [4.0.0](https://github.com/sourcefuse/loopback4-notifications/compare/v3.1.1...v4.0.0) (2022-06-29)


### Bug Fixes

* **provider:** fix import error for aws, pubnub and nodemailer ([#52](https://github.com/sourcefuse/loopback4-notifications/issues/52)) ([40eee0b](https://github.com/sourcefuse/loopback4-notifications/commit/40eee0b85a59e0c3f3b39db8d9e724f644d41967)), closes [#30](https://github.com/sourcefuse/loopback4-notifications/issues/30)


### BREAKING CHANGES

* **provider:** change import path for specific providers

## [3.1.1](https://github.com/sourcefuse/loopback4-notifications/compare/v3.1.0...v3.1.1) (2022-06-17)

# [3.1.0](https://github.com/sourcefuse/loopback4-notifications/compare/v3.0.4...v3.1.0) (2022-05-26)


### Bug Fixes

* **deps:** remove vulnerabilities ([#72](https://github.com/sourcefuse/loopback4-notifications/issues/72)) ([f3e6999](https://github.com/sourcefuse/loopback4-notifications/commit/f3e6999ae615f41fbb11522c3857bc7eb5f00241)), closes [#71](https://github.com/sourcefuse/loopback4-notifications/issues/71) [#71](https://github.com/sourcefuse/loopback4-notifications/issues/71)


### Features

* **provider:** apns provider added to notification service ([#64](https://github.com/sourcefuse/loopback4-notifications/issues/64)) ([ca6b120](https://github.com/sourcefuse/loopback4-notifications/commit/ca6b120d754827e89ec5dacc4e9905338312b7e7)), closes [#46](https://github.com/sourcefuse/loopback4-notifications/issues/46) [#46](https://github.com/sourcefuse/loopback4-notifications/issues/46)