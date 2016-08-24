Name: **SUSHRUTH SIVARAMAKRISHNAN**

Email: **sivsushruth@gmail.com**

Title:  **Implement an elixir backend for indexing and extending the database**

Mentors: **benoitc** and **Nicolas Dufour**

I cannot say how instrumental the entire team was, especially my mentor benoitc who patiently guided me through the entire process. I have learnt so much over the last few months that I feel I am now well equipped to handle all real world scaling, development and collaboration challenges. Thank you for the opportunity.

My goal was take on the task of adding Elixir support to Barrel. The project exceeded expectations in majority of sub tasks and a final few tasks are in progress. We have achieved to push the borders of the Erlang and Elixir world through our collective open source contributions. A lot of things have been introduced first time to the BEAM community and I hope the work is not only beneficial to Barrel DB consumers, but also the entire BEAM community in general. 

We are very close to a release, probably in the next few days. We have entire new core, support for Elixir robust replication and much more.

Working on Barrel DB with other contributors was probably the best thing I could have done this summers.
Continuous collaboration and development alongside experienced members of the BEAM community was very exciting. 

***

The work first got started with me updating docs and adding live websocket logs over the admin dashboard. Relevent PRs and commits are as follows:

* Adding Mix Support, CT, EUnit, Travis support, sample app, barrelJS support, compiler 
* Revert HUT usage
* Allow elixir embed and cleanup code
* Added barrel_websocket and websocket broadcast
* Lager event handler to broadcast
* Add codemirror to existing text areas
* Allow formatted results for log
* Use couch_util:json_apply_field instead of duplicate code
* Abstract logging and replaced all lager:<level> calls with ?log(level

***


* https://github.com/barrel-db/barrel-platform/commit/9685be4d83ec8d2569a9beeaa5d2b30d4b84acd6
* https://github.com/barrel-db/barrel-platform/commit/dcef34c5a129e22491a46511cf22e252f43380fd
* https://github.com/barrel-db/barrel-platform/commit/f68a990aa4cc5d84fe6d44a367f188525c1ffaeb
* https://github.com/barrel-db/barrel-platform/commit/a77480725b20f7bb58f259c7be298827e185fbcb
* https://github.com/barrel-db/barrel-platform/commit/243f7f26d490ba311083b74469eba5fe48d0027a
* https://github.com/barrel-db/barrel-platform/commit/a2ce3f306ff5b32bea9d432b6896535773bbe739
* https://github.com/barrel-db/barrel-platform/commit/4ba4fcf5ca660aa057d19c2ca9bed5f8b358caab
* https://github.com/barrel-db/barrel-platform/commit/53fc32d1a8a3787ab57abc333717e1fc7deed587
* https://github.com/barrel-db/barrel-platform/commit/1b4d3e5757aff109953f46aed7233c14232db2bb
* https://github.com/barrel-db/barrel-platform/commit/0565fa8101e59f1b2ded162f016217712be5f290
* https://github.com/barrel-db/barrel-platform/commit/fe2a5a1ce0ad9de88d0c43c99076aeaffe69cd9f
* https://github.com/barrel-db/barrel-platform/commit/8ffdf51275f1ffb780cfb54adb9069ec0398da96
* https://github.com/barrel-db/barrel-platform/commit/c426cdaf2ea86f54c511acf1272a322ef84f2c53
* https://github.com/barrel-db/barrel-platform/commit/ff69f6348756398d7264f061cfcad930431d2216
* https://github.com/barrel-db/barrel-platform/commit/175d05ff2c01b963642d0f4bc12b2a81aecc529b
* https://github.com/barrel-db/barrel-platform/commit/4de03793c28ea6720041a72242676ea30a1096b1
* https://github.com/barrel-db/barrel-platform/commit/7151aa2f9b8a254c452f4f18007c493afe389c86
* https://github.com/barrel-db/barrel-platform/commit/9bdd1f0f5d61bcc1e0c52217a064914b05f2538f
* https://github.com/barrel-db/barrel-platform/commit/6c5f6dfdb1e9ae1bf2b87e317838a53da190736e

***

I then had to create plugin to allow rebar3 to use Elixir and Mix dependencies. This is a seperate repo with active development. 

**rebar3_elixir_compile** **https://github.com/barrel-db/rebar3_elixir_compile**

It has auto Elixir and Mix discovery, ability to use Elixir deps in rebar projects.

rebar3_elixir_compile supports releases out of the box. You just need to add a pre release provider hook in your rebar.config.

The plugin expects your mix applications to be present in ./elixir_libs. All mix apps are automatically compiled along with their dependencies.

The plugin also creates ./_elixir_build to fetch and compile your dependencies specified in rebar.config.

Relevent commits are as follows: 


* https://github.com/barrel-db/rebar3_elixir_compile/commit/07d3005ef82bd1100cc4fb50aeeb2b7063f42dd6
* https://github.com/barrel-db/rebar3_elixir_compile/commit/e958ca3f5a859926e049bf03340fe6662e0cef36
* https://github.com/barrel-db/rebar3_elixir_compile/commit/21d3e45d189d8392a10af06fbe7cc8204bc497d5
* https://github.com/barrel-db/rebar3_elixir_compile/commit/71780d59d7587e81aed2a68307de716d5f3967b5
* https://github.com/barrel-db/rebar3_elixir_compile/commit/fd7e3147449b695a785d059b4c39409d3accf689
* https://github.com/barrel-db/rebar3_elixir_compile/commit/c5133c430801a95d8f94fa0239a3a9e2ab4e0569
* https://github.com/barrel-db/rebar3_elixir_compile/commit/c5133c430801a95d8f94fa0239a3a9e2ab4e0569
* https://github.com/barrel-db/rebar3_elixir_compile/commit/9e221dee93d6f1edc0491c55f714e23e0236bf71
* https://github.com/barrel-db/rebar3_elixir_compile/commit/97d30c8fa35f675a8a2074165d75a7cfeb1d0f7f
* https://github.com/barrel-db/rebar3_elixir_compile/commit/66b340b19e6538828ff24ecf488d9b258f892112
* https://github.com/barrel-db/rebar3_elixir_compile/commit/357eed9e915048b8470130aeb130a9e823ec868f
* https://github.com/barrel-db/rebar3_elixir_compile/commit/823b82863253af5cac0318451912cfa8b1e271eb
* https://github.com/barrel-db/rebar3_elixir_compile/commit/baad2b12b5022037cfcf9feca59820fa2fe582f4
* https://github.com/barrel-db/rebar3_elixir_compile/commit/bd74bcdaefc6232622c59bb1b45f3c03bca2a6d2
* https://github.com/barrel-db/rebar3_elixir_compile/commit/570df88775bbf2b47383a64846a25a4a175988f5
* https://github.com/barrel-db/rebar3_elixir_compile/commit/570df88775bbf2b47383a64846a25a4a175988f5
* https://github.com/barrel-db/rebar3_elixir_compile/commit/96cf9a4d629927cb52c162ead53725df4fd57484
* https://github.com/barrel-db/rebar3_elixir_compile/commit/26f6f9f7e409e03d5eb8daaa213d72ed80ca99cb
* https://github.com/barrel-db/rebar3_elixir_compile/commit/b449d1d8de454ecf2a22ecbc50354327219641e6
* https://github.com/barrel-db/rebar3_elixir_compile/commit/22a3fecde3a5965bef2a8b14f8119925767b352d
* https://github.com/barrel-db/rebar3_elixir_compile/commit/c35b2b0314555e3d281c3b9b18c54decdb0d5bb4
* https://github.com/barrel-db/rebar3_elixir_compile/commit/14928d1f9a63e04b940bab90454f5c477db6d245
* https://github.com/barrel-db/rebar3_elixir_compile/commit/c35b2b0314555e3d281c3b9b18c54decdb0d5bb4
* https://github.com/barrel-db/rebar3_elixir_compile/commit/a8eec56751d925449c226b4577fe1db43512bfa3
* https://github.com/barrel-db/rebar3_elixir_compile/commit/e443239bbaca9f044f94b930357214bb99b014b5
* https://github.com/barrel-db/rebar3_elixir_compile/commit/9da4b7e8f5025eedddaf53457e42667ae7daad98
* https://github.com/barrel-db/rebar3_elixir_compile/commit/9da4b7e8f5025eedddaf53457e42667ae7daad98
* https://github.com/barrel-db/rebar3_elixir_compile/commit/237ca08d05b2c76b9fd91ff81f25f149727bb13a
* https://github.com/barrel-db/rebar3_elixir_compile/commit/5a6c629424868476f0200fe81333016165053b00
* https://github.com/barrel-db/rebar3_elixir_compile/commit/fa132486bc3c7a63708477821c4d8a3addb96fd5
* https://github.com/barrel-db/rebar3_elixir_compile/commit/d3de1dd3cec8688dbd4d10ec14b14ec5387e6883
* https://github.com/barrel-db/rebar3_elixir_compile/commit/d3de1dd3cec8688dbd4d10ec14b14ec5387e6883
* https://github.com/barrel-db/rebar3_elixir_compile/commit/346844ff89e2de0b60c1a3dec10aaf3ef68ca8fa
* https://github.com/barrel-db/rebar3_elixir_compile/commit/5a59ebadaa174dce591168c2c10c588a34d19785
* https://github.com/barrel-db/rebar3_elixir_compile/commit/63338379d8b83dab8a81fc1be750c839a167d11d
* https://github.com/barrel-db/rebar3_elixir_compile/commit/63338379d8b83dab8a81fc1be750c839a167d11d
* https://github.com/barrel-db/rebar3_elixir_compile/commit/f11991ddfcb68ed57b187cecd0dc3567bc145bdd

***

**Barrel Admin**

Added text editors and linting
Added websocket connection for logs

* https://github.com/barrel-db/barrel_admin/commit/eb1faf289e6fb5b6a3bb5d3a995452bf6c69a40e
* https://github.com/barrel-db/barrel_admin/commit/04ac7a7c724c83f4a5e1ee94f9a9a14cb9f75511
* https://github.com/barrel-db/barrel_admin/commit/e55841f43567c07864f61c6da99dcc9f41585ff6
* https://github.com/barrel-db/barrel_admin/commit/ae5bd2d2cf92344779bbf323a78c6790bd3bf30a

***

**Hooks**

Barrel uses hooks to extend using a system of registering a function, module and arity, and then running it with some arguments from another module. Till now it supported only Erlang apps. Now it also supports Elixir and can be downloaded directly as a mix dependency. It also now has an Elixir API so that you can extend your Elixir app using Elixir conventions. 

Relevent commits are as follows:

Fix function check bug and introduce Elixir
* Basic tests and travis update
* Add reg and mreg example
* Introduce Elixir coding conventions
* Update readme

* https://github.com/sivsushruth/hooks/commit/2b06fe54aea26beee4ca780a016fe826ebc87eaf
* https://github.com/sivsushruth/hooks/commit/776ec7dda424f61817553f3950c7893f60be5751
* https://github.com/sivsushruth/hooks/commit/32b71b2f3bcdd814298cd4eae90b09b9f098af82
* https://github.com/sivsushruth/hooks/commit/2ca450cf4ceec9eb0b8957861a6bf8f80e47e6c8

***

**Other useful links(Repos, issues, discussions, codes)(Contributor or maintainer)**

* https://github.com/barrel-db/barrel-platform
* https://github.com/barrel-db/hooks
* https://github.com/barrel-db/rebar3_elixir_compile
* https://github.com/barrel-db/barrel_ui
* https://github.com/barrel-db/barrel_ex_logger
* https://github.com/barrel-db/barrel_admin
* https://github.com/barrel-db/barrel_ex
* https://github.com/sivsushruth/consolex
* https://github.com/barrel-db/jiffy/commit/2dc0608f8a11fb5e9c8ebbeb498a811e5e876df8
* https://barrel-db.atlassian.net/browse/BAR-53
* https://barrel-db.atlassian.net/browse/BAR-58
* https://barrel-db.atlassian.net/browse/BAR-57
* https://barrel-db.atlassian.net/browse/BAR-56
* https://barrel-db.atlassian.net/browse/BAR-55
* https://barrel-db.atlassian.net/browse/BAR-54
* https://github.com/barrel-db/rebar3_elixir_compile/issues/4
* https://github.com/barrel-db/rebar3_elixir_compile/issues/5
* https://github.com/barrel-db/rebar3_elixir_compile/issues/6
* https://github.com/barrel-db/rebar3_elixir_compile/issues/7
* https://github.com/barrel-db/rebar3_elixir_compile/issues/8
* https://github.com/barrel-db/rebar3_elixir_compile/issues/11
* https://github.com/barrel-db/rebar3_elixir_compile/issues/1

***

**In Progress/Pending goals include:**

* Filter and validations along with helpers in Elixir for barrel. 
* Start using rebar3_elixir_compile with barrel platform


