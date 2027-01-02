---
title: Open source
description: "81 merged pull requests across 31 repositories. Four examples of how review changed the patch."
url: /open-source/
hideMeta: true
tts: false
disableShare: true
ShowPostNavLinks: false
---

I built [Agent Delivery Loop (ADL)](/projects/#adl) to help Codex follow an issue through a patch, CI and code review. Here are four times a maintainer’s question changed what we tested or shipped.

## NVIDIA stdexec · Who owns the input?

[PR #2685](https://github.com/NVIDIA/stdexec/pull/2685) added runtime branching to a C++ sender pipeline. A reviewer spotted an extra copy. Letting the selected branch take the input directly reduced the operation state for a 4,096-byte input from 8,264 to 4,160 bytes on Apple Clang. A compile-time test guards against storing two copies again.

## Apache OpenDAL · Can a listing resume mid-file?

[PR #10500](https://github.com/apache/opendal/pull/10500) added checkpoints for Google Cloud Storage listings. A reviewer asked about multiple versions under one filename. The test restarted with a fresh client after the first entry and checked all 60 versions plus the next filename. All 61 entries matched an uninterrupted listing.

## Black · Does the improvement hold on ordinary files?

[PR #6056](https://github.com/psf/black/pull/6056) reused repeated strings during the syntax tree safety check. On a repetitive stress file, peak memory fell from 246.4 to 215.2 MiB. On the maintainer’s requested control of 16 Python standard library files, it went from 94.6 to 95.0 MiB. The output matched on both workloads.

## Chart.js · What if the pointer stays still?

[PR #12729](https://github.com/chartjs/Chart.js/pull/12729) fixed stale highlights when data moves under a stationary pointer. A maintainer found that clearing the highlight early broke click-only tooltips. The revised fix waits for pointer replay. Tests cover both behaviors.

## The full sample

On January 2, 2027, I reviewed **81 merged pull requests across 31 external repositories**. Codex worked on these contributions. The links below show the patches, discussions and upstream decisions. This is a dated sample of my work, not a count of fully autonomous merges.

- **apache/druid** · [#21364](https://github.com/apache/druid/pull/21364)
- **apache/opendal** · [#10539](https://github.com/apache/opendal/pull/10539), [#10500](https://github.com/apache/opendal/pull/10500)
- **cedar-policy/cedar** · [#2768](https://github.com/cedar-policy/cedar/pull/2768), [#2746](https://github.com/cedar-policy/cedar/pull/2746)
- **chartjs/Chart.js** · [#12729](https://github.com/chartjs/Chart.js/pull/12729), [#12721](https://github.com/chartjs/Chart.js/pull/12721), [#12727](https://github.com/chartjs/Chart.js/pull/12727)
- **comet-ml/opik** · [#9689](https://github.com/comet-ml/opik/pull/9689)
- **emscripten-core/emscripten** · [#28725](https://github.com/emscripten-core/emscripten/pull/28725), [#28731](https://github.com/emscripten-core/emscripten/pull/28731)
- **FailproofAI/failproofai** · [#1107](https://github.com/FailproofAI/failproofai/pull/1107), [#1031](https://github.com/FailproofAI/failproofai/pull/1031)
- **gin-gonic/gin** · [#5014](https://github.com/gin-gonic/gin/pull/5014), [#5008](https://github.com/gin-gonic/gin/pull/5008), [#5013](https://github.com/gin-gonic/gin/pull/5013)
- **herdrdev/herdr-app** · [#1295](https://github.com/herdrdev/herdr-app/pull/1295)
- **herdrdev/herdr-core** · [#631](https://github.com/herdrdev/herdr-core/pull/631), [#356](https://github.com/herdrdev/herdr-core/pull/356), [#353](https://github.com/herdrdev/herdr-core/pull/353), [#350](https://github.com/herdrdev/herdr-core/pull/350), [#363](https://github.com/herdrdev/herdr-core/pull/363)
- **huggingface/sentence-transformers** · [#4796](https://github.com/huggingface/sentence-transformers/pull/4796)
- **jub0t/Concat** · [#866](https://github.com/jub0t/Concat/pull/866)
- **kayak/pypika** · [#3592](https://github.com/kayak/pypika/pull/3592), [#3591](https://github.com/kayak/pypika/pull/3591), [#3598](https://github.com/kayak/pypika/pull/3598), [#3597](https://github.com/kayak/pypika/pull/3597), [#3590](https://github.com/kayak/pypika/pull/3590), [#3601](https://github.com/kayak/pypika/pull/3601), [#3602](https://github.com/kayak/pypika/pull/3602), [#3593](https://github.com/kayak/pypika/pull/3593), [#3584](https://github.com/kayak/pypika/pull/3584), [#3587](https://github.com/kayak/pypika/pull/3587), [#3586](https://github.com/kayak/pypika/pull/3586), [#3585](https://github.com/kayak/pypika/pull/3585), [#3588](https://github.com/kayak/pypika/pull/3588), [#3583](https://github.com/kayak/pypika/pull/3583), [#3589](https://github.com/kayak/pypika/pull/3589), [#3573](https://github.com/kayak/pypika/pull/3573)
- **Leaflet/Leaflet** · [#10768](https://github.com/Leaflet/Leaflet/pull/10768), [#10767](https://github.com/Leaflet/Leaflet/pull/10767), [#10762](https://github.com/Leaflet/Leaflet/pull/10762)
- **NVIDIA/stdexec** · [#2685](https://github.com/NVIDIA/stdexec/pull/2685), [#2690](https://github.com/NVIDIA/stdexec/pull/2690)
- **openclaw/openclaw** · [#231790](https://github.com/openclaw/openclaw/pull/231790)
- **posit-dev/py-shiny** · [#2619](https://github.com/posit-dev/py-shiny/pull/2619), [#2618](https://github.com/posit-dev/py-shiny/pull/2618)
- **promptfoo/promptfoo** · [#12534](https://github.com/promptfoo/promptfoo/pull/12534), [#12882](https://github.com/promptfoo/promptfoo/pull/12882), [#12535](https://github.com/promptfoo/promptfoo/pull/12535), [#12561](https://github.com/promptfoo/promptfoo/pull/12561)
- **psf/black** · [#6056](https://github.com/psf/black/pull/6056), [#6034](https://github.com/psf/black/pull/6034)
- **ReactiveX/RxJava** · [#8687](https://github.com/ReactiveX/RxJava/pull/8687), [#8685](https://github.com/ReactiveX/RxJava/pull/8685), [#8683](https://github.com/ReactiveX/RxJava/pull/8683), [#8682](https://github.com/ReactiveX/RxJava/pull/8682), [#8681](https://github.com/ReactiveX/RxJava/pull/8681), [#8680](https://github.com/ReactiveX/RxJava/pull/8680)
- **rstudio/shiny** · [#4493](https://github.com/rstudio/shiny/pull/4493)
- **schemathesis/schemathesis** · [#6199](https://github.com/schemathesis/schemathesis/pull/6199), [#6200](https://github.com/schemathesis/schemathesis/pull/6200), [#6198](https://github.com/schemathesis/schemathesis/pull/6198)
- **sqliteai/sqlite-vector** · [#64](https://github.com/sqliteai/sqlite-vector/pull/64)
- **superradcompany/microsandbox** · [#2251](https://github.com/superradcompany/microsandbox/pull/2251)
- **sveltejs/svelte** · [#19982](https://github.com/sveltejs/svelte/pull/19982), [#19959](https://github.com/sveltejs/svelte/pull/19959)
- **testcontainers/testcontainers-python** · [#1153](https://github.com/testcontainers/testcontainers-python/pull/1153), [#1154](https://github.com/testcontainers/testcontainers-python/pull/1154), [#1151](https://github.com/testcontainers/testcontainers-python/pull/1151), [#1150](https://github.com/testcontainers/testcontainers-python/pull/1150)
- **transact-rs/sqlx** · [#4614](https://github.com/transact-rs/sqlx/pull/4614)
- **UKGovernmentBEIS/inspect_ai** · [#6845](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6845), [#6701](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6701), [#6699](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6699), [#6700](https://github.com/UKGovernmentBEIS/inspect_ai/pull/6700)
- **unslothai/unsloth** · [#27794](https://github.com/unslothai/unsloth/pull/27794)
- **usememos/memos** · [#6873](https://github.com/usememos/memos/pull/6873)
- **WebAssembly/wabt** · [#2985](https://github.com/WebAssembly/wabt/pull/2985), [#2978](https://github.com/WebAssembly/wabt/pull/2978)
