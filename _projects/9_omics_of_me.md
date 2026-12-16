---
layout: page
title: Omics of me — sequencing my twin and me
description: From a childhood photo to a 60× pangenome answer — testing childhood & East Asian PGS, whole-genome IBD, CNVs, SVs, chrM, and 256 obesity genes to ask honestly whether DNA explains why I've been the heavier fraternal twin since elementary school.
img: assets/img/omics_pipeline.png
importance: 1
category: personal genomics
---

<style>
@import url('https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600&family=IBM+Plex+Mono:wght@400;500&display=swap');
.omx{--you:#d05a4f;--bro:#3b73c4;--grn:#2f9e6e;--vio:#7a55c4;--amb:#c79a3a;--sand:#e3c58e;
  --txt:var(--global-text-color);--mut:var(--global-text-color-light);
  --card:var(--global-card-bg-color);--ln:var(--global-divider-color);
  --tint:#f6f2ea;--track:#ece6db;--ok:#eaf5ee;--warn:#fdf6e7;--warn-bd:#e6cf98;color:var(--txt)}
html[data-theme=dark] .omx{--tint:#23252e;--track:#2c2e38;--ok:#16251d;--warn:#2a2518;--warn-bd:#5c4b22}
.omx h2,.omx h3{font-family:"Fraunces",serif;font-weight:600;color:var(--txt)}
.omx .lead{font-size:15px;line-height:1.62;color:var(--txt)}
.omx .mut{color:var(--mut)}
.omx-mono{font-family:"IBM Plex Mono",monospace}
.omx-emblem{display:flex;align-items:center;gap:18px;flex-wrap:wrap;margin:.4rem 0 0}
.omx-emblem img{height:46px;width:auto}
.omx-emblem .x{color:var(--mut);font-size:13px}
.omx-flow{position:relative;margin:1.6rem 0 1rem}
.omx-step{position:relative;padding:0 0 2rem 58px;min-height:42px}
.omx-step::before{content:"";position:absolute;left:18px;top:8px;bottom:-4px;width:2px;background:linear-gradient(#e0a39b,var(--ln))}
.omx-step:last-child::before{display:none}
.omx-num{position:absolute;left:0;top:0;width:38px;height:38px;border-radius:50%;background:var(--you);color:#fff;
  display:flex;align-items:center;justify-content:center;font-family:"Fraunces",serif;font-weight:600;font-size:17px;
  box-shadow:0 3px 9px rgba(208,90,79,.32)}
.omx-step h3{font-size:19px;margin:.15rem 0 .5rem;letter-spacing:-.01em}
.omx-step p{font-size:14.5px;line-height:1.62;color:var(--txt);margin:.45rem 0}
.omx-step .sub{font-family:"IBM Plex Mono",monospace;font-size:11.5px;color:var(--mut);text-transform:uppercase;letter-spacing:.12em}
.omx-fig{border:1px solid var(--ln);border-radius:14px;background:var(--card);padding:14px;margin:.8rem 0}
.omx-fig img{max-width:100%;border-radius:8px;display:block}
.omx-cap{font-size:12px;color:var(--mut);margin-top:8px;line-height:1.48}
.omx-note{border:1px solid var(--warn-bd);border-radius:12px;background:var(--warn);padding:11px 14px;margin:.75rem 0;font-size:13px;line-height:1.55;color:var(--txt)}
.omx-note b{color:var(--txt)}
.omx-anc{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;margin:.6rem 0}
.omx-anc .col{border:1px solid var(--ln);border-radius:14px;padding:14px 10px;text-align:center;background:var(--card)}
.omx-anc .ttl{font-weight:600;font-size:13px;color:var(--txt)}
.omx-anc .ic{height:62px;display:flex;align-items:center;justify-content:center;margin:6px 0}
.omx-anc .note{font-size:11px;color:var(--mut);line-height:1.35}
.omx-anc .ok{background:var(--ok)}
.omx-cites{display:flex;flex-wrap:wrap;gap:7px;margin:.7rem 0 .2rem}
.omx-cites a,.omx-cites span{font-family:"IBM Plex Mono",monospace;font-size:10.5px;color:var(--txt);background:var(--tint);
  border:1px solid var(--ln);border-radius:999px;padding:3px 9px;text-decoration:none}
.omx-scale{position:relative;height:16px;border-radius:8px;margin:34px 0 38px;
  background:linear-gradient(90deg,#dfe6ef,#bcd3f0 28%,#f3c4bd 55%,#e8d6ae);border:1px solid var(--ln)}
.omx-mk{position:absolute;top:22px;transform:translateX(-50%);font-size:9.5px;color:var(--mut);font-family:"IBM Plex Mono",monospace;text-align:center;line-height:1.25;white-space:nowrap}
.omx-mk.L{transform:none;text-align:left}.omx-mk.R{transform:translateX(-100%);text-align:right}
.omx-needle{position:absolute;top:-6px;width:4px;height:28px;border-radius:2px;background:var(--you);transform:translateX(-50%);box-shadow:0 0 0 3px rgba(208,90,79,.18)}
.omx-needle .l{position:absolute;top:-22px;left:0;transform:none;white-space:nowrap;font-size:11px;font-weight:600;color:var(--you)}
.omx-needle.ghost{background:#8a93a0;width:2.5px;opacity:.75;box-shadow:none}
.omx-needle.ghost .l{top:-21px;left:auto;right:0;transform:none;color:var(--mut);font-size:10px;font-weight:500}
.omx-tiles{display:grid;grid-template-columns:repeat(4,1fr);gap:9px;margin:1rem 0 .7rem}
.omx-tile{border:1px solid var(--ln);border-radius:11px;padding:11px 12px;background:var(--tint)}
.omx-tile .v{font-family:"Fraunces",serif;font-weight:600;font-size:23px;line-height:1.05;color:var(--txt)}
.omx-tile .k{font-size:10.5px;color:var(--mut);margin-top:5px;font-family:"IBM Plex Mono",monospace;line-height:1.3}
/* IBD karyogram */
.omx-ibd-lg{display:flex;flex-wrap:wrap;gap:12px;font-size:11.5px;color:var(--mut);margin:4px 0 8px;font-family:"IBM Plex Mono",monospace}
.omx-ibd-lg .sw{display:inline-block;width:10px;height:10px;border-radius:2px;margin-right:5px;vertical-align:middle}
.omx-ibd-wrap{overflow-x:auto}
.omx-ibd-wrap svg{display:block;width:100%;min-width:520px;height:auto}
/* Interactive 22-trait PGS diverging bars */
.omx-tabs{display:flex;flex-wrap:wrap;gap:6px;margin:.6rem 0 .8rem}
.omx-tab{font-family:"IBM Plex Mono",monospace;font-size:11px;padding:4px 10px;border-radius:999px;
  border:1px solid var(--ln);background:var(--tint);color:var(--txt);cursor:pointer;transition:all .15s}
.omx-tab.on{background:var(--you);color:#fff;border-color:var(--you)}
.omx-zhead{display:grid;grid-template-columns:255px 1fr 58px;gap:8px;font-family:"IBM Plex Mono",monospace;
  font-size:10px;color:var(--mut);padding:0 0 6px;border-bottom:1px solid var(--ln);margin-bottom:4px}
.omx-zrow{display:grid;grid-template-columns:255px 1fr 58px;align-items:center;gap:8px;margin:4px 0;font-size:12px}
.omx-zrow .znm{color:var(--txt);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.omx-zrow .ztag{font-family:"IBM Plex Mono",monospace;font-size:9.5px;color:var(--mut);margin-left:4px}
.omx-ztrack{position:relative;height:18px;background:var(--track);border-radius:4px;overflow:hidden}
.omx-zband{position:absolute;top:0;bottom:0;left:31.5%;width:37%;background:rgba(128,138,150,.13)}
.omx-zmid{position:absolute;top:0;bottom:0;left:50%;width:1.5px;background:var(--mut);opacity:.65}
.omx-zcut{position:absolute;top:0;bottom:0;width:1px;border-left:1px dashed var(--mut);opacity:.45}
.omx-zbar{position:absolute;top:2.5px;bottom:2.5px;border-radius:3px}
.omx-zval{font-family:"IBM Plex Mono",monospace;font-size:11px;text-align:right;font-weight:600}
/* Loci table */
.omx-loci{width:100%;border-collapse:collapse;font-size:12.5px;margin:.5rem 0;color:var(--txt)}
.omx-loci th{text-align:left;font-family:"IBM Plex Mono",monospace;font-size:10px;letter-spacing:.05em;text-transform:uppercase;color:var(--mut);padding:6px 7px;border-bottom:1px solid var(--ln)}
.omx-loci td{padding:7px 7px;border-bottom:1px solid var(--ln);vertical-align:middle}
.omx-loci .gt{font-family:"IBM Plex Mono",monospace;font-weight:600}
.omx-pill{display:inline-block;font-size:10px;padding:2px 8px;border-radius:999px;font-weight:600;white-space:nowrap}
.omx-pill.b{background:#cfe0f5;color:#23507f}.omx-pill.y{background:#fadcd9;color:#992f26}.omx-pill.s{background:#dde1e7;color:#5a626d}
/* 60x layer grid */
.omx-layers{display:grid;grid-template-columns:1fr 1fr;gap:12px;margin:.7rem 0}
.omx-layer{border:1px solid var(--ln);border-radius:13px;padding:13px 14px;background:var(--card)}
.omx-layer .lh{font-weight:600;font-size:13.5px;color:var(--txt);display:flex;justify-content:space-between;align-items:center;gap:6px;margin-bottom:5px}
.omx-layer .lb{font-family:"IBM Plex Mono",monospace;font-size:10px;padding:2px 7px;border-radius:999px;background:var(--tint);color:var(--mut);border:1px solid var(--ln)}
.omx-layer p{font-size:12.8px;line-height:1.52;color:var(--mut);margin:0}
.omx-layer b{color:var(--txt)}
.omx-concl{background:#0f1216;color:#fff;border:1px solid var(--ln);border-radius:16px;padding:22px 24px;margin:1.1rem 0}
.omx-concl h3{color:#fff;font-size:20px;margin:0 0 8px}
.omx-concl p{color:#e6eaef;font-size:14.8px;line-height:1.66;margin:0 0 .6rem}
.omx-concl p:last-child{margin-bottom:0}
.omx-concl em{color:#f3a39b;font-style:normal;font-weight:600}
@media(max-width:680px){
  .omx-anc,.omx-layers{grid-template-columns:1fr}
  .omx-tiles{grid-template-columns:repeat(2,1fr)}
  .omx-zhead,.omx-zrow{grid-template-columns:135px 1fr 48px}
}
</style>

<div class="omx">

<blockquote style="border-left:3px solid #e2c3bf; margin:1rem 0; padding:.35rem 0 .35rem 1rem; color:var(--global-text-color-light); font-size:14px"><b>A personal-genomics side project (Phase 2 complete)</b> — and an exercise in honest reasoning. <b>n = 2</b> East-Asian fraternal twins, exploratory and hypothesis-generating. Strictly molecular / research framing; no clinical or causal claim is made or implied.</blockquote>

<h2>It started with a photo</h2>

<div style="max-width:230px;margin:1rem auto 0">
  {% include figure.liquid loading="eager" path="assets/img/omics_childhood.jpg" title="My twin brother and me as kids" class="img-fluid rounded z-depth-1" %}
</div>
<div class="omx-cap" style="max-width:460px;margin:.45rem auto 0;text-align:center">My fraternal twin brother and me as kids — that's me on the left. Same birthday, same home, same dinner table, and yet I've been the heavier one since elementary school.</div>

<p class="lead">For most of my life, <i>"why am I the bigger one?"</i> was just a family joke. Then I stepped into <b>bioinformatics</b> at the <b>ZJU–UoE Joint Institute (ZJE)</b> — and realised I could stop guessing and actually <i>ask the data</i>.</p>

<div class="omx-emblem">
  <img src="{{ '/assets/img/logo_zju.png' | relative_url }}" alt="Zhejiang University">
  <span class="x">×</span>
  <img src="{{ '/assets/img/logo_uoe.png' | relative_url }}" alt="University of Edinburgh">
</div>

<p class="lead">So I followed the question all the way down — from a tube of blood to 3 billion base-pairs, then went back for a deeper <b>Phase 2</b> pass to audit every layer that a basic SNP-array check misses: gVCF reference blocks, childhood age-10 &amp; East-Asian polygenic scores, whole-genome IBD segmentation, read-depth CNVs, pangenome SVs, STRs, mitochondrial DNA, and 256 obesity/metabolic genes. Here is that complete flow.</p>

<div class="omx-flow">

<div class="omx-step">
  <div class="omx-num">1</div>
  <div class="sub">From blood to reads</div>
  <h3>Two brothers, two 60× genomes</h3>
  <p>I reached out to <b>BGI</b>, gave a tube of whole blood, and had <b>both</b> of our genomes sequenced at <b>~60× depth</b> on the <b>DNBSEQ</b> paired-end 150 bp platform (<span class="omx-mono">mosdepth</span> autosomal median depth: <b>60.5×</b> for me, <b>63.7×</b> for my brother; Q30 ≈ 94.8%). At ~60×, we don't just genotype common SNPs — we can also interrogate rare variants, indels, copy-number changes, structural variants, and 4,600×–7,100× mitochondrial coverage.</p>
  <div style="display:flex;align-items:center;gap:16px;flex-wrap:wrap;margin:.7rem 0 .2rem">
    <svg width="30" height="42" viewBox="0 0 30 42" fill="none"><g stroke="#8a93a0" stroke-width="1.7" stroke-linecap="round"><path d="M9 5c0 6.5 12 6.5 12 13s-12 6.5-12 13"/><path d="M21 5c0 6.5-12 6.5-12 13s12 6.5 12 13"/><path d="M11 9.5h8M10 15h10M10 23h10M11 28.5h8"/></g></svg>
    <span style="color:#bbb;font-size:20px">→</span>
    <span class="omx-emblem" style="margin:0"><img src="{{ '/assets/img/logo_bgi.webp' | relative_url }}" alt="BGI" style="height:26px"></span>
    <span style="color:#bbb;font-size:20px">→</span>
    <svg width="92" height="48" viewBox="0 0 60 46"><g><rect x="4" y="6" width="22" height="5" rx="2.5" fill="#2f9e6e"/><rect x="30" y="6" width="16" height="5" rx="2.5" fill="#3b73c4"/><rect x="10" y="15" width="18" height="5" rx="2.5" fill="#c79a3a"/><rect x="32" y="15" width="20" height="5" rx="2.5" fill="#d05a4f"/><rect x="4" y="24" width="14" height="5" rx="2.5" fill="#3b73c4"/><rect x="22" y="24" width="24" height="5" rx="2.5" fill="#2f9e6e"/><rect x="8" y="33" width="20" height="5" rx="2.5" fill="#d05a4f"/><rect x="32" y="33" width="14" height="5" rx="2.5" fill="#c79a3a"/></g></svg>
    <span class="mut omx-mono" style="font-size:11.5px">PE150 · 60.5× / 63.7× median</span>
  </div>
  <p class="mut" style="font-size:13px">Timeline: <b>May 18</b> blood drawn → BGI · <b>Jun 2</b> library prep · <b>Jun 4</b> sequencing done · <b>Jun 6</b> Phase 1 HPC pipeline · <b>Phase 2</b> full local 60× WGS multi-layer audit.</p>
</div>

<div class="omx-step">
  <div class="omx-num">2</div>
  <div class="sub">Why a pangenome, not the standard reference</div>
  <h3>The standard genome isn't built for me</h3>
  <p>The textbook linear reference, <b>GRCh38 (hg38)</b>, is built largely from <b>European-ancestry</b> DNA. Projecting both of our genomes onto the 1000 Genomes panel via <span class="omx-mono">somalier ancestry</span> confirms <b>100.0% East-Asian (EAS)</b> ancestry for both of us. Aligning East-Asian reads to a single European-leaning sequence quietly loses accuracy right where we differ from it — so we aligned to the <b>HPRC v1.1 pangenome graph</b> woven from many ancestries at once.</p>
  <div class="omx-anc">
    <div class="col">
      <div class="ttl">hg38</div>
      <div class="ic">
        <svg width="48" height="58" viewBox="0 0 54 64"><g fill="#3b73c4"><path d="M27 2c4 0 5 4 3 7l-3-2z"/><rect x="18" y="6" width="18" height="17" rx="5"/><path d="M15 24h24l-3 12 2 24h-7l-4-15h-1l-4 15h-7l2-24z"/><path d="M7 26h10v7a5 8 0 0 1-5 8 5 8 0 0 1-5-8z"/></g><rect x="21" y="13" width="12" height="2.6" fill="#fff"/><rect x="26" y="9" width="2.4" height="11" fill="#fff"/><g stroke="#3b73c4" stroke-width="3" stroke-linecap="round"><path d="M44 16v28"/><path d="M39 21h10"/></g></svg>
      </div>
      <div class="note">European-ancestry reference (a medieval knight)</div>
    </div>
    <div class="col">
      <div class="ttl">me · 100% EAS</div>
      <div class="ic">
        <svg width="48" height="58" viewBox="0 0 54 64"><g fill="#d05a4f"><ellipse cx="12" cy="12" rx="7" ry="2.6"/><ellipse cx="42" cy="12" rx="7" ry="2.6"/><path d="M18 12a9 7 0 0 1 18 0z"/><circle cx="27" cy="18" r="5"/><path d="M19 24h16l8 36h-32z"/></g><rect x="24" y="30" width="6" height="18" rx="2" fill="#fff" opacity=".85"/></svg>
      </div>
      <div class="note">East-Asian genome (a Tang civil official)</div>
    </div>
    <div class="col ok">
      <div class="ttl">pangenome ✅</div>
      <div class="ic">
        <svg width="74" height="54" viewBox="0 0 74 56">
          <g transform="translate(-3,9) scale(0.6)"><circle cx="22" cy="10" r="7" fill="#3b73c4"/><path d="M15 19c-3 1-5 4-5 8l-1 12 4 1 1-9h1l-2 16h4l1-12h2l1 12h4l-2-16h1l1 9 4-1-1-12c0-4-2-7-5-8z" fill="#3b73c4"/></g>
          <g transform="translate(22,2) scale(0.72)"><circle cx="22" cy="10" r="7" fill="#d05a4f"/><path d="M15 19c-3 1-5 4-5 8l-1 12 4 1 1-9h1l-2 16h4l1-12h2l1 12h4l-2-16h1l1 9 4-1-1-12c0-4-2-7-5-8z" fill="#d05a4f"/></g>
          <g transform="translate(48,9) scale(0.6)"><circle cx="22" cy="10" r="7" fill="#2f9e6e"/><path d="M15 19c-3 1-5 4-5 8l-1 12 4 1 1-9h1l-2 16h4l1-12h2l1 12h4l-2-16h1l1 9 4-1-1-12c0-4-2-7-5-8z" fill="#2f9e6e"/></g>
        </svg>
      </div>
      <div class="note">many ancestries → fits more people</div>
    </div>
  </div>
  <div class="omx-cites">
    <a href="https://www.biorxiv.org/content/10.1101/2025.09.29.678807v1" target="_blank" rel="noopener">vg Giraffe pangenome mapping · bioRxiv 2025</a>
    <span>HPRC pangenome · Liao et al., Nature 2023</span>
    <span>somalier ancestry · EAS prob = 1.0000</span>
  </div>
</div>

<div class="omx-step">
  <div class="omx-num">3</div>
  <div class="sub">Mapping with vg Giraffe</div>
  <h3>How reads find their place in a graph</h3>
  <p><b>KMC</b> counts each twin's k-mers to sample a <b>personalized pangenome graph</b> (<span class="omx-mono">vg haplotypes</span>), <b>Giraffe</b> aligns reads directly onto graph paths, <span class="omx-mono">vg pack / call</span> calls graph structural variants, and <span class="omx-mono">vg surject</span> projects alignments onto linear GRCh38 coordinates as a standard <span class="omx-mono">BAM</span>.</p>
  <div class="omx-fig">
    {% include figure.liquid loading="lazy" path="assets/img/vg_workflow.png" title="vg Giraffe workflow" class="img-fluid" %}
    <div class="omx-cap">The vg / Giraffe pangenome mapping workflow: reads → personalized graph → graph alignment → surject to a linear BAM + graph SV calling.</div>
  </div>
</div>

<div class="omx-step">
  <div class="omx-num">4</div>
  <div class="sub">Variant calling with Clair3 &amp; gVCFs</div>
  <h3>Finding where my letters changed — and proving where they didn't</h3>
  <p><b>Clair3</b> reads out per-position SNVs and indels with two neural networks working in tandem — a fast <b>pileup CNN</b> for clear sites and a deeper <b>full-alignment CNN</b> near indels and repeats. Crucially, we retained both brothers' full <b>gVCFs</b> (including homozygous-reference <span class="omx-mono">0/0</span> coverage blocks), so we can later tell a genuine 60× reference call from a missing site.</p>
  <div class="omx-fig">
    <svg viewBox="0 0 372 100" style="width:100%;max-width:500px;display:block;margin:2px auto">
      <text x="6" y="13" font-size="11" fill="#8a93a0" font-family="monospace">read stack at one position</text>
      <g transform="translate(6,20)">
        <rect x="0" y="0" width="15" height="13" fill="#2f9e6e"/><rect x="16" y="0" width="15" height="13" fill="#3b73c4"/><rect x="32" y="0" width="15" height="13" fill="#c79a3a"/><rect x="48" y="0" width="15" height="13" fill="#d05a4f"/><rect x="64" y="0" width="15" height="13" fill="#2f9e6e"/><rect x="80" y="0" width="15" height="13" fill="#3b73c4"/>
        <rect x="0" y="14" width="15" height="13" fill="#2f9e6e"/><rect x="16" y="14" width="15" height="13" fill="#3b73c4"/><rect x="32" y="14" width="15" height="13" fill="#c79a3a"/><rect x="48" y="14" width="15" height="13" fill="#3b73c4"/><rect x="64" y="14" width="15" height="13" fill="#2f9e6e"/><rect x="80" y="14" width="15" height="13" fill="#3b73c4"/>
        <rect x="0" y="28" width="15" height="13" fill="#2f9e6e"/><rect x="16" y="28" width="15" height="13" fill="#3b73c4"/><rect x="32" y="28" width="15" height="13" fill="#c79a3a"/><rect x="48" y="28" width="15" height="13" fill="#d05a4f"/><rect x="64" y="28" width="15" height="13" fill="#2f9e6e"/><rect x="80" y="28" width="15" height="13" fill="#3b73c4"/>
        <rect x="0" y="42" width="15" height="13" fill="#2f9e6e"/><rect x="16" y="42" width="15" height="13" fill="#3b73c4"/><rect x="32" y="42" width="15" height="13" fill="#c79a3a"/><rect x="48" y="42" width="15" height="13" fill="#3b73c4"/><rect x="64" y="42" width="15" height="13" fill="#2f9e6e"/><rect x="80" y="42" width="15" height="13" fill="#3b73c4"/>
        <rect x="0" y="56" width="15" height="13" fill="#2f9e6e"/><rect x="16" y="56" width="15" height="13" fill="#3b73c4"/><rect x="32" y="56" width="15" height="13" fill="#c79a3a"/><rect x="48" y="56" width="15" height="13" fill="#d05a4f"/><rect x="64" y="56" width="15" height="13" fill="#2f9e6e"/><rect x="80" y="56" width="15" height="13" fill="#3b73c4"/>
        <rect x="47" y="-3" width="17" height="75" fill="none" stroke="#d05a4f" stroke-width="2" rx="2"/>
      </g>
      <path d="M118 48 h24" stroke="#999" stroke-width="2"/>
      <g transform="translate(152,22)">
        <g fill="#7a55c4"><circle cx="6" cy="6" r="4"/><circle cx="6" cy="20" r="4"/><circle cx="6" cy="34" r="4"/><circle cx="6" cy="48" r="4"/><circle cx="30" cy="14" r="4"/><circle cx="30" cy="28" r="4"/><circle cx="30" cy="42" r="4"/><circle cx="54" cy="24" r="4"/></g>
        <g stroke="#cbb8e6" stroke-width="1"><path d="M6 6l24 8M6 6l24 22M6 20l24-6M6 20l24 14M6 34l24-6M6 34l24 8M6 48l24-6M6 48l24-20M30 14l24 10M30 28l24-4M30 42l24-18"/></g>
      </g>
      <text x="156" y="90" font-size="10" fill="#8a93a0" font-family="monospace">small CNN</text>
      <path d="M220 48 h22" stroke="#999" stroke-width="2"/>
      <rect x="246" y="36" width="48" height="26" rx="5" fill="#fdeceb" stroke="#d05a4f"/>
      <text x="270" y="53" font-size="13" fill="#d05a4f" text-anchor="middle" font-family="monospace" font-weight="600">0/1</text>
      <text x="304" y="52" font-size="10" fill="#8a93a0">fast ·</text><text x="304" y="64" font-size="10" fill="#8a93a0">most sites</text>
    </svg>
    <div class="omx-cap"><b>Pileup model — fast first pass.</b> The column of bases stacked over each position feeds a small network; most sites are settled instantly.</div>
  </div>
  <div class="omx-fig">
    <svg viewBox="0 0 372 100" style="width:100%;max-width:500px;display:block;margin:2px auto">
      <text x="6" y="13" font-size="11" fill="#8a93a0" font-family="monospace">full local alignment window (gray = indel gap)</text>
      <g transform="translate(6,20)">
        <rect x="0" y="0" width="13" height="12" fill="#2f9e6e"/><rect x="14" y="0" width="13" height="12" fill="#3b73c4"/><rect x="28" y="0" width="13" height="12" fill="#e6e3da"/><rect x="42" y="0" width="13" height="12" fill="#c79a3a"/><rect x="56" y="0" width="13" height="12" fill="#d05a4f"/><rect x="70" y="0" width="13" height="12" fill="#2f9e6e"/><rect x="84" y="0" width="13" height="12" fill="#3b73c4"/>
        <rect x="0" y="13" width="13" height="12" fill="#2f9e6e"/><rect x="14" y="13" width="13" height="12" fill="#3b73c4"/><rect x="28" y="13" width="13" height="12" fill="#7a55c4"/><rect x="42" y="13" width="13" height="12" fill="#c79a3a"/><rect x="56" y="13" width="13" height="12" fill="#d05a4f"/><rect x="70" y="13" width="13" height="12" fill="#2f9e6e"/><rect x="84" y="13" width="13" height="12" fill="#3b73c4"/>
        <rect x="0" y="26" width="13" height="12" fill="#2f9e6e"/><rect x="14" y="26" width="13" height="12" fill="#3b73c4"/><rect x="28" y="26" width="13" height="12" fill="#e6e3da"/><rect x="42" y="26" width="13" height="12" fill="#c79a3a"/><rect x="56" y="26" width="13" height="12" fill="#d05a4f"/><rect x="70" y="26" width="13" height="12" fill="#2f9e6e"/><rect x="84" y="26" width="13" height="12" fill="#3b73c4"/>
        <rect x="0" y="39" width="13" height="12" fill="#2f9e6e"/><rect x="14" y="39" width="13" height="12" fill="#3b73c4"/><rect x="28" y="39" width="13" height="12" fill="#7a55c4"/><rect x="42" y="39" width="13" height="12" fill="#c79a3a"/><rect x="56" y="39" width="13" height="12" fill="#d05a4f"/><rect x="70" y="39" width="13" height="12" fill="#2f9e6e"/><rect x="84" y="39" width="13" height="12" fill="#3b73c4"/>
        <rect x="0" y="52" width="13" height="12" fill="#2f9e6e"/><rect x="14" y="52" width="13" height="12" fill="#3b73c4"/><rect x="28" y="52" width="13" height="12" fill="#e6e3da"/><rect x="42" y="52" width="13" height="12" fill="#c79a3a"/><rect x="56" y="52" width="13" height="12" fill="#d05a4f"/><rect x="70" y="52" width="13" height="12" fill="#2f9e6e"/><rect x="84" y="52" width="13" height="12" fill="#3b73c4"/>
      </g>
      <path d="M112 48 h22" stroke="#999" stroke-width="2"/>
      <g transform="translate(144,14)">
        <g fill="#7a55c4"><circle cx="6" cy="6" r="3.6"/><circle cx="6" cy="18" r="3.6"/><circle cx="6" cy="30" r="3.6"/><circle cx="6" cy="42" r="3.6"/><circle cx="6" cy="54" r="3.6"/><circle cx="28" cy="12" r="3.6"/><circle cx="28" cy="24" r="3.6"/><circle cx="28" cy="36" r="3.6"/><circle cx="28" cy="48" r="3.6"/><circle cx="50" cy="18" r="3.6"/><circle cx="50" cy="30" r="3.6"/><circle cx="50" cy="42" r="3.6"/><circle cx="72" cy="30" r="3.6"/></g>
        <g stroke="#cbb8e6" stroke-width=".8"><path d="M6 6l22 6M6 18l22-6M6 30l22 6M6 42l22 6M6 54l22-6M28 12l22 6M28 24l22 6M28 36l22-6M28 48l22-6M50 18l22 12M50 30l22 0M50 42l22-12"/></g>
      </g>
      <text x="148" y="90" font-size="10" fill="#8a93a0" font-family="monospace">deeper CNN</text>
      <path d="M224 48 h22" stroke="#999" stroke-width="2"/>
      <rect x="248" y="36" width="48" height="26" rx="5" fill="#f2ecfb" stroke="#7a55c4"/>
      <text x="272" y="53" font-size="13" fill="#7a55c4" text-anchor="middle" font-family="monospace" font-weight="600">1/1</text>
      <text x="306" y="52" font-size="10" fill="#8a93a0">hard ·</text><text x="306" y="64" font-size="10" fill="#8a93a0">indels</text>
    </svg>
    <div class="omx-cap"><b>Full-alignment model — for the hard sites.</b> Near indels and repeats, the entire 2-D local alignment is re-read by a deeper network.</div>
  </div>
</div>

<div class="omx-step">
  <div class="omx-num">5</div>
  <div class="sub">Joint genotyping, relatedness &amp; whole-genome IBD</div>
  <h3>Putting the two of us side by side — and catching a subtle QC trap</h3>
  <p><b>GLnexus</b> merges both gVCFs into a single 6.24M-site matrix (1.79M high-confidence discordant sites with both <span class="omx-mono">GQ ≥ 20, DP ≥ 10</span>). Then we mapped exactly where along all 22 autosomes and our maternal X chromosome we inherited identical versus opposite parental chromosomes.</p>
  <div class="omx-fig">
    <svg viewBox="0 0 372 96" style="width:100%;max-width:500px;display:block;margin:2px auto">
      <text x="6" y="12" font-size="10" fill="#8a93a0" font-family="monospace">per-sample gVCFs</text>
      <text x="10" y="26" font-size="9" fill="#8a93a0" font-family="monospace">me</text>
      <g transform="translate(8,30)"><rect x="0" y="0" width="20" height="9" rx="2" fill="#2f9e6e"/><rect x="0" y="11" width="20" height="9" rx="2" fill="#e6e3da"/><rect x="0" y="22" width="20" height="9" rx="2" fill="#3b73c4"/><rect x="0" y="33" width="20" height="9" rx="2" fill="#e6e3da"/><rect x="0" y="44" width="20" height="9" rx="2" fill="#d05a4f"/></g>
      <text x="36" y="26" font-size="9" fill="#8a93a0" font-family="monospace">bro</text>
      <g transform="translate(34,30)"><rect x="0" y="0" width="20" height="9" rx="2" fill="#2f9e6e"/><rect x="0" y="11" width="20" height="9" rx="2" fill="#c79a3a"/><rect x="0" y="22" width="20" height="9" rx="2" fill="#3b73c4"/><rect x="0" y="33" width="20" height="9" rx="2" fill="#e6e3da"/><rect x="0" y="44" width="20" height="9" rx="2" fill="#d05a4f"/></g>
      <path d="M62 50 h26" stroke="#aaa" stroke-width="2"/>
      <path d="M94 30 h40 l-13 15 v13 l-14 5 v-18 z" fill="none" stroke="#7a55c4" stroke-width="2" stroke-linejoin="round"/>
      <text x="96" y="74" font-size="9" fill="#8a93a0" font-family="monospace">GLnexus</text>
      <path d="M142 50 h22" stroke="#aaa" stroke-width="2"/>
      <text x="174" y="24" font-size="9" fill="#8a93a0" font-family="monospace">joint VCF · 2 samples</text>
      <g transform="translate(176,30)">
        <rect x="0" y="0" width="20" height="9" rx="2" fill="#2f9e6e"/><rect x="22" y="0" width="20" height="9" rx="2" fill="#2f9e6e"/>
        <rect x="0" y="11" width="20" height="9" rx="2" fill="#e6e3da"/><rect x="22" y="11" width="20" height="9" rx="2" fill="#c79a3a"/>
        <rect x="0" y="22" width="20" height="9" rx="2" fill="#3b73c4"/><rect x="22" y="22" width="20" height="9" rx="2" fill="#3b73c4"/>
        <rect x="0" y="33" width="20" height="9" rx="2" fill="#e6e3da"/><rect x="22" y="33" width="20" height="9" rx="2" fill="#e6e3da"/>
        <rect x="0" y="44" width="20" height="9" rx="2" fill="#d05a4f"/><rect x="22" y="44" width="20" height="9" rx="2" fill="#d05a4f"/>
        <rect x="-3" y="-3" width="48" height="59" fill="none" stroke="#bbb" stroke-width="1" rx="3"/>
      </g>
    </svg>
    <div class="omx-cap"><b>Joint genotyping.</b> Two per-sample gVCFs merge into one harmonized 2-sample matrix, while the raw gVCFs remain on hand to verify homozygous-reference (<span class="omx-mono">0/0</span>) coverage blocks.</div>
  </div>

  <p class="sub" style="margin-top:1rem">First — how much DNA do we actually share?</p>
  <div class="omx-scale">
    <div class="omx-mk L" style="left:0%">unrelated · 0</div>
    <div class="omx-mk" style="left:25%">half-sib · 0.125</div>
    <div class="omx-mk" style="left:50%">avg DZ · 0.250</div>
    <div class="omx-mk R" style="left:100%">MZ · 0.500</div>
    <div class="omx-needle ghost" style="left:43.4%"><span class="l">← v1 KING 0.217</span></div>
    <div class="omx-needle" style="left:56.6%"><span class="l">somalier QC 0.283 (56.5% IBD) →</span></div>
  </div>
  <div class="omx-tiles">
    <div class="omx-tile"><div class="v">56.5–61.6%</div><div class="k">true IBD sharing (extra-similar DZ)</div></div>
    <div class="omx-tile"><div class="v">36.5%</div><div class="k">IBD=2 identical diploid (999 Mb)</div></div>
    <div class="omx-tile"><div class="v">13.3%</div><div class="k">IBD=0 opposite alleles (365 Mb)</div></div>
    <div class="omx-tile"><div class="v">72.4%</div><div class="k">maternal chrX identical (109 Mb)</div></div>
  </div>
  <div class="omx-note"><b>Methodological catch from Phase 2:</b> in v1, unfiltered <span class="omx-mono">plink2 KING</span> gave kinship <b>0.217</b> (IBS0 = 0.047). Auditing the raw calls showed why: <span class="omx-mono">GLnexus --config DeepVariant_unfiltered</span> emits <span class="omx-mono">0/0</span> at zero-depth sites (<span class="omx-mono">DP=0, GQ=1</span>), artificially doubling IBS0. On 16,270 curated <span class="omx-mono">somalier</span> sites (relatedness <b>0.565</b>, kinship <b>0.283</b>, IBS0 = 1.5%) and a 3.96M-SNP 500 kb Viterbi HMM (<b>36.5% IBD=2 · 50.2% IBD=1 · 13.3% IBD=0</b>, π̂ = 0.616), we are confirmed fraternal twins who — by normal meiotic lottery — actually share <i>more</i> than half our DNA.</div>

  <p class="sub" style="margin-top:1.1rem">Second — our whole-genome IBD0 / IBD1 / IBD2 karyogram (hover any band)</p>
  <div class="omx-fig">
    <div class="omx-ibd-lg">
      <span><i class="sw" style="background:var(--grn)"></i>IBD=2 / chrX same (36.5% auto · 72.4% X)</span>
      <span><i class="sw" style="background:var(--sand)"></i>IBD=1 · 1 shared haplotype (50.2%)</span>
      <span><i class="sw" style="background:var(--you)"></i>IBD=0 / chrX opposite (13.3% auto · 27.6% X)</span>
    </div>
    <div class="omx-ibd-wrap" id="omxIbd"></div>
    <div class="omx-cap">500 kb HMM IBD segmentation across chr1–22 + hemizygous maternal chrX. Any locus inside green <b>IBD=2</b> blocks (like <b>chr20</b>, 83.3% identical, or <b>MC4R</b> on chr18) is genetically identical between us unless hit by a <i>de novo</i> mutation — and screening deep IBD=2 interiors found <b>0 coding <i>de novo</i> SNVs</b> (69 private SNVs, 100% non-coding). Conversely, <b>ADCY3</b> sits inside an orange <b>IBD=0</b> block on chr2 (19.5–27.5 Mb), producing opposite homozygotes.</div>
  </div>
</div>

<div class="omx-step">
  <div class="omx-num">6</div>
  <div class="sub">Childhood, East-Asian &amp; multi-trait obesity genetics</div>
  <h3>Asking the weight question properly: age-10 body size, 100% EAS PGS &amp; 49 gVCF-resolved loci</h3>
  <p>Phase 1 only tested two European-derived adult BMI scores and left classic loci like <b>FTO</b> and <b>MC4R</b> unresolved (<span class="omx-mono">NOT_FOUND</span> in the joint VCF because homozygous-reference <span class="omx-mono">0/0</span> sites aren't emitted). In Phase 2 we fixed every blind spot: resolved all <b>49 classic, East-Asian (BBJ), and childhood-BMI loci</b> directly in our per-sample gVCFs (33–89× depth, <b>0 missing</b>), and scored <b>22 harmonized PGS Catalog traits</b> spanning age-10 body size, birth weight, 100% East-Asian BMI, body composition, metabolic rate, lipids, and sleep.</p>

  <div class="omx-fig">
    <svg viewBox="0 0 372 84" style="width:100%;max-width:500px;display:block;margin:2px auto">
      <text x="6" y="12" fill="#8a93a0" font-size="10" font-family="monospace">one variant</text>
      <rect x="6" y="20" width="96" height="24" rx="5" fill="none" stroke="#3b73c4" stroke-width="1.6"/>
      <text x="12" y="36" fill="#3b73c4" font-size="10" font-family="monospace">chr2:24.9M A&gt;G</text>
      <path d="M108 32 h20" stroke="#aaa" stroke-width="2"/>
      <text x="132" y="13" fill="#8a93a0" font-size="9" font-family="monospace">VEP + GTEx + AM</text>
      <g font-family="monospace" font-size="8.5">
        <rect x="132" y="18" width="76" height="15" rx="7.5" fill="#eef6f0" stroke="#2f9e6e"/><text x="139" y="28.5" fill="#2f9e6e">gene · ADCY3</text>
        <rect x="214" y="18" width="66" height="15" rx="7.5" fill="#f2ecfb" stroke="#7a55c4"/><text x="221" y="28.5" fill="#7a55c4">p.Ser107Pro</text>
        <rect x="132" y="37" width="82" height="15" rx="7.5" fill="#e9f1fb" stroke="#3b73c4"/><text x="139" y="47.5" fill="#3b73c4">GTEx 50+ eQTL</text>
        <rect x="220" y="37" width="84" height="15" rx="7.5" fill="#fdeceb" stroke="#d05a4f"/><text x="227" y="47.5" fill="#d05a4f">AlphaMissense</text>
      </g>
    </svg>
    <div class="omx-cap"><b>Annotation &amp; gVCF resolution.</b> Combining Ensembl VEP 113, per-sample gVCFs, AlphaMissense, and GTEx v10 turns bare coordinates into strand-verified genotypes and tissue eQTLs.</div>
  </div>

  <p class="sub" style="margin-top:1rem">Part A — Key landmarks + all 7 discordant sites among 49 curated BMI loci (0 missing)</p>
  <div style="overflow-x:auto">
  <table class="omx-loci">
    <tr><th>locus · rsID</th><th>group</th><th>me (DP)</th><th>bro (DP)</th><th>risk allele</th><th>more risk</th></tr>
    <tr><td><b>FTO</b> · rs1421085 <span class="mut">(gVCF 0/0)</span></td><td>classic causal</td><td class="gt">T/T <span class="mut">(53×)</span></td><td class="gt">T/T <span class="mut">(78×)</span></td><td class="gt">C</td><td><span class="omx-pill s">same (0 vs 0)</span></td></tr>
    <tr><td><b>MC4R</b> · rs17782313 <span class="mut">(gVCF 0/0)</span></td><td>classic satiety</td><td class="gt">T/T <span class="mut">(72×)</span></td><td class="gt">T/T <span class="mut">(59×)</span></td><td class="gt">C</td><td><span class="omx-pill s">same (0 vs 0)</span></td></tr>
    <tr><td><b>TMEM18</b> · rs2867125</td><td>childhood &amp; adult</td><td class="gt">C/C <span class="mut">(87×)</span></td><td class="gt">C/C <span class="mut">(74×)</span></td><td class="gt">C</td><td><span class="omx-pill s">same (2 vs 2)</span></td></tr>
    <tr><td><b>NEGR1</b> · rs2815752</td><td>tags 45-kb del</td><td class="gt">A/A <span class="mut">(60×)</span></td><td class="gt">A/A <span class="mut">(85×)</span></td><td class="gt">A</td><td><span class="omx-pill s">same (2 vs 2)</span></td></tr>
    <tr><td><b>ADCY3</b> · rs11676272 <span class="mut">(p.Ser107Pro)</span></td><td>childhood / IBD=0</td><td class="gt">A/A <span class="mut">(44×)</span></td><td class="gt">G/G <span class="mut">(80×)</span></td><td class="gt">G</td><td><span class="omx-pill b">brother (+2)</span></td></tr>
    <tr><td><b>ADCY3/RBJ</b> · rs713586</td><td>childhood / IBD=0</td><td class="gt">T/T <span class="mut">(61×)</span></td><td class="gt">C/C <span class="mut">(64×)</span></td><td class="gt">C</td><td><span class="omx-pill b">brother (+2)</span></td></tr>
    <tr><td><b>GNPDA2</b> · rs10938397</td><td>classic global</td><td class="gt">A/G <span class="mut">(44×)</span></td><td class="gt">G/G <span class="mut">(53×)</span></td><td class="gt">G</td><td><span class="omx-pill b">brother (+1)</span></td></tr>
    <tr><td><b>MTCH2</b> · rs10838738</td><td>classic global</td><td class="gt">A/G <span class="mut">(60×)</span></td><td class="gt">G/G <span class="mut">(61×)</span></td><td class="gt">G</td><td><span class="omx-pill b">brother (+1)</span></td></tr>
    <tr><td><b>PAX6</b> · rs652722</td><td>East-Asian BBJ</td><td class="gt">T/T <span class="mut">(52×)</span></td><td class="gt">C/T <span class="mut">(89×)</span></td><td class="gt">C</td><td><span class="omx-pill b">brother (+1)</span></td></tr>
    <tr><td><b>MAP2K5</b> · rs2241423</td><td>classic global</td><td class="gt">A/G <span class="mut">(54×)</span></td><td class="gt">A/A <span class="mut">(57×)</span></td><td class="gt">G</td><td><span class="omx-pill y">me (+1)</span></td></tr>
    <tr><td><b>ELP3</b> · rs13253111</td><td>childhood BMI</td><td class="gt">A/G <span class="mut">(62×)</span></td><td class="gt">G/G <span class="mut">(80×)</span></td><td class="gt">A</td><td><span class="omx-pill y">me (+1)</span></td></tr>
  </table>
  </div>
  <p class="mut" style="font-size:13px">Of 49 audited loci (including East-Asian <span class="omx-mono">CDKAL1, PCSK1, GP2, KLF9, ALDH2</span> and childhood <span class="omx-mono">OLFM4, HOXB5, LEPR, MC3R</span>), <b>42 are identical</b> (both of us are homozygous protective <span class="omx-mono">T/T</span> at <b>FTO</b> and <b>MC4R</b>) and across the 7 discordant loci, <b>5 favor my leaner brother vs only 2 favoring me</b>. Notably, at <b>ADCY3 rs11676272</b> — the #1 discordant driver in the age-10 body size PGS — my brother is homozygous for the <span class="omx-mono">G</span> risk allele, which GTEx v10 shows strongly reduces brain <span class="omx-mono">ADCY3</span> expression across 12 brain regions (<span class="omx-mono">p = 10⁻¹²</span>).</p>

  <p class="sub" style="margin-top:1.1rem">Part B — 22-trait PGS head-to-head (calibrated by independent chromosome segregation)</p>
  <p style="font-size:13.8px">In v1, plotting raw uncentered <span class="omx-mono">plink2</span> averages made <span class="omx-mono">PGS002313</span> look like a 54% vs 100% gap simply because the score sat near zero. In Phase 2, every PGS is computed strictly across high-QC matched sites (zero hom-ref omission bias) and scaled into a <b>within-twin Z-score</b> using the empirical standard deviation across 22 independent chromosomes (<span class="omx-mono">|Z| &lt; 1</span> = typical Mendelian sibling noise; dashed lines = <span class="omx-mono">p = 0.05</span>):</p>
  <div class="omx-fig">
    <div class="omx-tabs" id="omxPgsTabs">
      <button class="omx-tab on" data-g="ALL">All 22 traits</button>
      <button class="omx-tab" data-g="CORE">Childhood &amp; BMI</button>
      <button class="omx-tab" data-g="META">Body Comp &amp; Metabolic</button>
      <button class="omx-tab" data-g="LIP">Lipids &amp; Sleep</button>
    </div>
    <div class="omx-zhead">
      <span>trait · PGS ID</span>
      <span style="display:flex;justify-content:space-between"><span>← leaner brother higher</span><span>me higher →</span></span>
      <span style="text-align:right">Z (chr22)</span>
    </div>
    <div id="omxPgsChart"></div>
    <div class="omx-cap">Positive coral bars = higher genetic predisposition in me (<b>RYX-1</b>); negative blue bars = higher in my leaner brother (<b>RYZ-1</b>). Gray shaded zone = ±1 SD expected sibling variation. Notice how <b>both age-10 body size scores (-0.85, -1.53)</b> and <b>birth weight (-0.91)</b> lean toward my brother, <b>both 100% East-Asian BMI scores (+0.06, +0.09)</b> are dead-equal zero, and I actually lean slightly <b>taller / higher BMR</b> (+0.84 to +1.58). The only nominal <span class="omx-mono">p &lt; 0.05</span> trait across 22 tests (uncorrected) is 100% EAS LDL cholesterol (+2.19).</div>
  </div>
  <div class="omx-cites">
    <span>Age-10 body size · Richardson BMJ 2020 · Tanigawa 2022</span>
    <span>100% EAS BMI · Shim 2023 (PRS-CSx) · Weissbrod BBJ 2022</span>
    <span>Global BMI · Khera 2019 · Yengo 2018</span>
    <span>GTEx v10 · PGS Catalog GRCh38</span>
  </div>
</div>

<div class="omx-step">
  <div class="omx-num">7</div>
  <div class="sub">Beyond SNPs — what 60× pangenome WGS actually buys you</div>
  <h3>CNVs, pangenome SVs, 256 rare/regulatory genes, STRs &amp; chrM</h3>
  <p>A SNP chip stops at common variants. Because we sequenced at 60× on a pangenome graph, Phase 2 audited every non-SNP genetic layer where a hidden childhood-obesity driver could live:</p>

  <div class="omx-layers">
    <div class="omx-layer">
      <div class="lh">1 kb Read-Depth CNVs <span class="lb">mosdepth</span></div>
      <p><b>Zero discordant CNVs</b> across 16p11.2 (<b>SH2B1</b>), GPRC5B 21 kb, NPY4R, FTO, MC4R, LEPR, ADCY3, BDNF, PWS 15q11–13, and X-linked HTR2C / BRS3. Both of us carry the exact same heterozygous <b>NEGR1 45-kb upstream deletion</b> (~0.91 CN). <i>Technical catch:</i> in the <span class="omx-mono">AMY1</span> tandem repeat, <span class="omx-mono">vg haplotypes</span> projected all my reads onto <span class="omx-mono">AMY1C</span> (0× on <span class="omx-mono">AMY1A/B</span>) — a classic personalized-graph paralog artifact; summing all three paralogs still yields higher estimated <span class="omx-mono">AMY1</span> copies in me (~5.5 vs ~3.7).</p>
    </div>
    <div class="omx-layer">
      <div class="lh">Pangenome Structural Variants <span class="lb">vg call</span></div>
      <p>Filtered <b>72,449</b> non-ref graph SVs (≥ 20 bp) down to <b>3,209</b> high-confidence discordant SVs (≥ 50 bp). Intersecting with 103 key obesity genes (±25 kb) yielded 14 intronic/flanking Alu/VNTR calls and <b>0 coding-exon disruptions</b> (the sole exonic hit is a 55 bp 3'UTR insertion in <span class="omx-mono">TMEM18</span> carried by my leaner brother).</p>
    </div>
    <div class="omx-layer">
      <div class="lh">256-Gene Rare, chrX &amp; Regulatory <span class="lb">VEP · AlphaMissense</span></div>
      <p>Expanded from classic leptin–melanocortin genes to <b>256 genes</b> (including UKB exome genes <span class="omx-mono">GPR75, MC3R, BSN, APBA1, GIPR</span> and hemizygous chrX): <b>0 rare pathogenic monogenic obesity LoFs</b> and <b>0 rare recessive hits</b>. Ultra-rare non-coding/missense candidates (<span class="omx-mono">ADRB3, BDNF, BRS3</span>) scored benign/unconserved (AlphaMissense &lt; 0.08, negative GERP); the sole <span class="omx-mono">likely_pathogenic</span> metabolic missense (<span class="omx-mono">LIPE</span> p.Arg611Cys, AM = 0.683) sits in my leaner brother.</p>
    </div>
    <div class="omx-layer">
      <div class="lh">STRs &amp; Mitochondrial DNA <span class="lb">EH · chrM</span></div>
      <p><b>ExpansionHunter</b> genotyped 38 repeat loci (21 showing normal Mendelian twin segregation, 0 pathogenic expansions). On <b>chrM</b> (4,600×–7,100×), <b>40/40 variants are 100% concordant homoplasmic</b> — a clean maternal positive control. Blood mtDNA copy number is 30.9% lower in me (<b>158 vs 229</b> copies/cell), a known peripheral state biomarker correlated with adiposity &amp; leukocyte composition rather than germline DNA.</p>
    </div>
  </div>

  <div class="omx-fig">
    {% include figure.liquid loading="lazy" path="assets/img/omics_phase2_summary.png" title="Phase 2 four-panel genomic summary" class="img-fluid rounded" zoomable=true %}
    <div class="omx-cap"><b>Phase 2 four-panel summary</b> (click to zoom): (A) 22-trait childhood, East-Asian &amp; metabolic PGS divergence; (B) 500 kb whole-genome IBD karyogram; (C) chromosome-level polygenic tug-of-war showing opposing chromosomes canceling out; (D) 60× read-depth copy-number audit across obesity CNV loci.</div>
  </div>
</div>

<div class="omx-step">
  <div class="omx-num">8</div>
  <div class="sub">The answer</div>
  <h3>An airtight negative — and why the project is called <i>Omics</i>, not <i>Genomics</i></h3>
  <p>Every layer of germline DNA we can read from 60× pangenome WGS now agrees: <b>zero</b> rare monogenic obesity variants, <b>zero</b> coding <i>de novo</i> mutations in IBD=2 blocks, <b>zero</b> discordant obesity CNVs or exonic SVs, <b>40/40</b> identical mtDNA sites, <b>dead-equal</b> 100% East-Asian BMI polygenic scores (<span class="omx-mono">Z = +0.06</span>), and both <b>age-10 body size PGSs</b> plus <b>5 of 7 discordant classic loci</b> (led by opposite-homozygote <span class="omx-mono">ADCY3</span>) leaning toward my <i>leaner</i> brother.</p>
</div>

</div>

<div class="omx-concl">
  <h3>So — why have I been heavier since elementary school?</h3>
  <p>On 60× whole-genome DNA, <em>germline genetics does not explain it</em> — and ruling out SNPs, East-Asian &amp; childhood PGSs, SVs, CNVs, chrX, and rare coding/regulatory variants makes that conclusion far stronger than a quick SNP check. Fraternal twins almost always develop with <em>two separate placentas</em> (dichorionic): subtle differences in intrauterine nutrition, birth weight, early-life catch-up growth, epigenetic programming, gut microbiome establishment, and small daily eating/activity habits compounding across childhood can establish a lasting weight divergence even at the exact same dinner table.</p>
  <p>That turns an honest genomic null into the clearest possible roadmap for the rest of <em>Omics of me</em> — moving beyond DNA into epigenomics, microbiome, and metabolic profiling.</p>
</div>

<p class="omx-cap" style="margin-top:1rem">Tooling: vg Giraffe (HPRC v1.1 pangenome) · Clair3 (gVCFs) · GLnexus · somalier · mosdepth · ExpansionHunter · Ensembl VEP 113 + AlphaMissense · GTEx v10 · PGS Catalog GRCh38. Raw FASTQ alignment ran on HPC; Phase 2 multi-layer analysis ran locally on a 2.2 GB core archive. — <a href="{{ '/assets/omics_dashboard.html' | relative_url }}" target="_blank" rel="noopener">open the full Phase 2 interactive dashboard</a></p>

</div>

<script>
(function(){
  // 1. Render interactive 23-chromosome IBD karyogram
  var ibd={"1":[[0.5,3.5,2],[3.5,7.0,1],[7.0,15.0,0],[15.0,38.5,1],[38.5,78.0,2],[78.0,89.0,1],[89.0,110.5,0],[110.5,120.0,1],[120.0,146.5,2],[146.5,159.0,1],[159.0,167.5,2],[167.5,178.5,1],[178.5,193.5,0],[193.5,200.0,1],[200.0,219.0,0],[219.0,249.0,1]],"2":[[0.0,19.5,1],[19.5,27.5,0],[27.5,47.0,1],[47.0,89.0,2],[89.5,128.5,1],[128.5,133.5,2],[133.5,157.0,1],[157.0,203.5,2],[203.5,223.0,1],[223.0,226.5,0],[226.5,240.5,1],[240.5,242.5,2]],"3":[[0.0,22.0,0],[22.0,122.0,2],[122.0,147.0,1],[147.0,151.0,2],[151.0,187.0,1],[187.0,198.5,0]],"4":[[0.0,17.0,2],[17.0,38.0,1],[38.0,59.5,0],[59.5,76.5,1],[76.5,88.0,0],[88.0,92.5,1],[92.5,104.0,0],[104.0,155.0,1],[155.0,182.0,2],[182.0,190.5,1]],"5":[[0.0,1.0,0],[1.0,14.0,1],[14.0,124.5,2],[124.5,145.5,1],[145.5,154.5,0],[154.5,181.5,1]],"6":[[0.0,1.0,1],[1.0,3.0,2],[3.0,47.0,1],[47.0,73.5,2],[73.5,115.0,1],[115.0,151.5,2],[151.5,171.0,1]],"7":[[0.0,56.5,1],[56.5,66.0,0],[66.0,79.0,1],[79.0,81.0,2],[81.0,122.5,1],[122.5,140.5,0],[140.5,147.0,1],[147.0,152.0,0],[152.0,159.5,1]],"8":[[0.0,19.5,1],[19.5,23.0,0],[23.0,42.0,1],[42.0,145.5,2]],"9":[[0.0,9.5,0],[9.5,33.5,1],[33.5,108.0,2],[108.0,118.0,1],[118.0,134.5,0],[134.5,138.5,1]],"10":[[0.0,7.0,1],[7.0,30.5,2],[30.5,53.5,1],[53.5,89.5,2],[89.5,91.5,0],[91.5,95.5,1],[95.5,101.5,0],[101.5,114.0,1],[114.0,122.5,2],[122.5,134.0,1]],"11":[[0.0,27.0,1],[27.0,29.0,0],[29.0,96.0,1],[96.0,111.0,2],[111.0,129.0,1],[129.0,131.0,2],[131.0,135.5,1]],"12":[[0.0,3.5,1],[3.5,15.5,2],[15.5,27.5,1],[27.5,31.0,0],[31.0,35.0,1],[35.0,37.0,0],[37.0,128.5,1],[128.5,133.5,0]],"13":[[16.0,24.0,1],[24.0,26.0,0],[26.0,28.0,1],[28.0,46.0,2],[46.0,79.5,1],[79.5,96.5,0],[96.5,108.0,1],[108.0,114.5,2]],"14":[[18.0,26.0,0],[26.0,28.0,1],[28.0,36.5,0],[36.5,41.0,1],[41.0,43.0,0],[43.0,47.0,1],[47.0,56.0,0],[56.0,72.0,1],[72.0,107.0,2]],"15":[[19.5,20.0,0],[20.0,27.0,2],[27.0,42.0,1],[42.0,44.5,2],[44.5,63.5,1],[63.5,65.5,2],[65.5,80.0,1],[80.0,92.0,2],[92.0,102.0,1]],"16":[[0.0,21.5,0],[21.5,57.0,1],[57.0,61.5,0],[61.5,73.5,1],[73.5,85.0,2],[85.0,90.5,1]],"17":[[0.0,0.5,1],[0.5,13.5,2],[13.5,37.5,1],[37.5,65.0,2],[65.0,73.0,1],[73.0,80.0,0],[80.0,83.5,1]],"18":[[0.0,5.0,0],[5.0,49.0,1],[49.0,70.0,2],[70.0,76.5,1],[76.5,80.5,0]],"19":[[0.0,1.0,1],[1.0,17.0,0],[17.0,33.0,1],[33.5,36.5,0],[36.5,38.5,1],[38.5,59.0,0]],"20":[[0.0,4.0,1],[4.0,8.5,2],[8.5,10.5,1],[10.5,60.0,2],[60.0,64.5,1]],"21":[[5.0,11.0,2],[12.5,18.5,1],[18.5,26.5,2],[26.5,47.0,1]],"22":[[10.5,17.0,1],[17.0,22.0,0],[22.0,32.0,1],[32.0,37.0,2],[37.0,48.0,0],[48.0,51.0,1]],"X":[[2.5,23.0,0],[23.0,130.0,2],[130.0,156.0,0]]};
  var chrs=["1","2","3","4","5","6","7","8","9","10","11","12","13","14","15","16","17","18","19","20","21","22","X"];
  var cols={2:"#2f9e6e",1:"#e3c58e",0:"#d05a4f"};
  var names={2:"IBD=2 (identical)",1:"IBD=1 (1 shared)",0:"IBD=0 (opposite)"};
  var el=document.getElementById("omxIbd");
  if(el){
    var W=640,H=190,padL=24,padB=20,padT=10,maxMb=252,step=(W-padL-8)/chrs.length,bw=step*0.66;
    var s='<svg viewBox="0 0 '+W+' '+H+'" role="img" aria-label="Whole-genome IBD karyogram">';
    [0,50,100,150,200,250].forEach(function(mb){
      var y=H-padB-(mb/maxMb)*(H-padB-padT);
      s+='<line x1="'+padL+'" x2="'+(W-6)+'" y1="'+y.toFixed(1)+'" y2="'+y.toFixed(1)+'" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>';
      if(mb%100===0) s+='<text x="'+(padL-4)+'" y="'+(y+3).toFixed(1)+'" text-anchor="end" font-size="8" fill="#8a93a0" font-family="monospace">'+mb+'</text>';
    });
    chrs.forEach(function(c,i){
      var x=padL+i*step+(step-bw)/2;
      (ibd[c]||[]).forEach(function(seg){
        var y1=H-padB-(seg[1]/maxMb)*(H-padB-padT);
        var y2=H-padB-(seg[0]/maxMb)*(H-padB-padT);
        var stLab=(c==="X"?(seg[2]===2?"maternal chrX identical":"maternal chrX opposite"):names[seg[2]]);
        s+='<rect x="'+x.toFixed(1)+'" y="'+y1.toFixed(1)+'" width="'+bw.toFixed(1)+'" height="'+Math.max(1.2,y2-y1).toFixed(1)+'" fill="'+cols[seg[2]]+'"><title>chr'+c+': '+seg[0]+'–'+seg[1]+' Mb · '+stLab+'</title></rect>';
      });
      s+='<text x="'+(x+bw/2).toFixed(1)+'" y="'+(H-5)+'" text-anchor="middle" font-size="8.5" fill="#8a93a0" font-family="monospace">'+c+'</text>';
    });
    // Key BMI locus markers
    [["2",24.9,"ADCY3 (opposite homozygotes, bro +2)","#3b73c4"],["4",45.2,"GNPDA2 (bro +1)","#3b73c4"],["8",28.2,"ELP3 (me +1)","#d05a4f"],["15",67.8,"MAP2K5 (me +1)","#d05a4f"],["16",53.8,"FTO (both T/T protective)","#111827"],["18",60.4,"MC4R (both T/T protective)","#111827"]].forEach(function(m){
      var idx=chrs.indexOf(m[0]),cx=padL+idx*step+step/2,cy=H-padB-(m[1]/maxMb)*(H-padB-padT);
      s+='<circle cx="'+cx.toFixed(1)+'" cy="'+cy.toFixed(1)+'" r="3.4" fill="#fff" stroke="'+m[3]+'" stroke-width="1.8"><title>'+m[2]+'</title></circle>';
    });
    s+='</svg>';
    el.innerHTML=s;
  }

  // 2. Render interactive 22-trait PGS diverging chart
  var pgs=[
    ["Age-10 body size (295 SNPs)","PGS000716","CORE",-0.85],
    ["Age-10 body size (13k SNPs)","PGS000999","CORE",-1.53],
    ["Birth weight (828k SNPs)","PGS002105","CORE",-0.91],
    ["Age-10 height (24k SNPs)","PGS000998","CORE",0.84],
    ["Adult BMI · 100% EAS (Shim)","PGS003886","CORE",0.06],
    ["Adult BMI · 100% EAS (BBJ)","PGS002360","CORE",0.09],
    ["Adult BMI · Khera 2019 (2.1M)","PGS000027","CORE",-1.41],
    ["Adult BMI · Weissbrod (1.1M)","PGS002313","CORE",-0.64],
    ["Adult BMI · GIANT 941 SNPs","PGS000298","CORE",-1.45],
    ["Body fat percentage","PGS004374","META",-0.20],
    ["Waist–hip ratio (WHR)","PGS002356","META",0.50],
    ["WHR adjusted for BMI","PGS003485","META",0.54],
    ["Standing height · 100% EAS","PGS002368","META",1.06],
    ["Standing height · GIANT","PGS000297","META",1.58],
    ["Basal metabolic rate (BMR)","PGS003903","META",1.19],
    ["Fasting insulin (adjBMI)","PGS005276","META",-0.03],
    ["Type 2 diabetes · 100% EAS","PGS003444","META",0.88],
    ["Triglycerides · 100% EAS","PGS004658","LIP",-0.42],
    ["HDL cholesterol · 100% EAS","PGS003878","LIP",1.66],
    ["LDL cholesterol · 100% EAS","PGS004643","LIP",2.19],
    ["Sleep duration","PGS002196","LIP",-0.76],
    ["Chronotype (morningness)","PGS002209","LIP",1.19]
  ];
  var chart=document.getElementById("omxPgsChart"),tabs=document.getElementById("omxPgsTabs");
  function drawPgs(grp){
    if(!chart) return;
    var maxZ=2.7,h="";
    pgs.filter(function(r){return grp==="ALL"||r[2]===grp;}).forEach(function(r){
      var z=r[3],pct=Math.min(50,Math.abs(z)/maxZ*50),left=z>=0?50:(50-pct),col=z>=0?"var(--you)":"var(--bro)";
      var cutL=(50-1.96/maxZ*50).toFixed(1),cutR=(50+1.96/maxZ*50).toFixed(1);
      h+='<div class="omx-zrow"><div class="znm" title="'+r[0]+' ('+r[1]+')">'+r[0]+'<span class="ztag">'+r[1]+'</span></div>'
        +'<div class="omx-ztrack"><div class="omx-zband"></div><div class="omx-zcut" style="left:'+cutL+'%"></div><div class="omx-zcut" style="left:'+cutR+'%"></div><div class="omx-zmid"></div>'
        +'<div class="omx-zbar" style="left:'+left.toFixed(2)+'%;width:'+Math.max(0.8,pct).toFixed(2)+'%;background:'+col+'"></div></div>'
        +'<div class="omx-zval" style="color:'+col+'">'+(z>0?"+":"")+z.toFixed(2)+(Math.abs(z)>=1.96?"*":"")+'</div></div>';
    });
    chart.innerHTML=h;
  }
  drawPgs("ALL");
  if(tabs){
    tabs.addEventListener("click",function(e){
      var b=e.target.closest(".omx-tab"); if(!b) return;
      tabs.querySelectorAll(".omx-tab").forEach(function(x){x.classList.remove("on");});
      b.classList.add("on"); drawPgs(b.getAttribute("data-g"));
    });
  }
})();
</script>
