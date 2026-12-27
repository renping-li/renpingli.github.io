---
layout: archive
title: ""
permalink: /data_code/
author_profile: true
---

<style>
ol {
  counter-reset: pub-counter;
  list-style: none;
  padding-left: 0;
}
ol > li {
  counter-increment: pub-counter;
  position: relative;
  padding-left: 1.8em;
}
ol > li::before {
  content: counter(pub-counter) ".";
  position: absolute;
  left: 0;
  color: #0A3161;
  font-weight: 600;
  font-size: 1.1em;
}
.data-entry {
  margin-bottom: 1.5em;
}
.data-title {
  font-size: 110%;
}
.data-row {
  margin-top: 0.35em;
  display: flex;
  flex-wrap: wrap;
  align-items: baseline;
  gap: 0.2em;
}
.data-label {
  font-size: 0.82em;
  font-weight: 600;
  color: #0A3161;
  margin-right: 0.2em;
  white-space: nowrap;
}
.data-row a {
  display: inline-block;
  padding: 0.15em 0.55em;
  font-size: 0.82em;
  font-weight: 500;
  color: #B31942;
  border: 1px solid rgba(179, 25, 66, 0.35);
  border-radius: 3px;
  text-decoration: none;
  transition: all 0.15s ease;
}
.data-row a:hover {
  background: #B31942;
  color: #fff;
  text-decoration: none;
  border-color: #B31942;
}
.data-note {
  margin-top: 0.15em;
  margin-left: 0.1em;
  font-size: 0.82em;
  color: #555;
}
</style>

<ol>
<li>
<div class="data-entry">
<div class="data-title">Investment Bank Consolidation and Municipal Finance</div>
<div><em>(Li, 2025)</em></div>
<div class="data-row"><span class="data-label">Replication:</span> <a href="https://github.com/renping-li/MuniUnderwriterMA" target="_blank">GitHub Repository</a></div>
<div class="data-row"><span class="data-label">Data:</span> <a href="https://github.com/renping-li/MuniUnderwriterMA/blob/main/SCRIPT_hand_search_M%26A.csv" target="_blank">Municipal Bond Underwriter M&As, 1970-2022</a></div>
</div>
</li>

<li>
<div class="data-entry">
<div class="data-title">The Welfare Benefits of Pay-As-You-Go Financing</div>
<div><em>(Gertler, Green, Li, &amp; Sraer, 2025)</em></div>
<div class="data-row"><span class="data-label">Code:</span> <a href="https://github.com/renping-li/renpingli.github.io/blob/master/files/ReusableFiles/TikTak.m" target="_blank">TikTak.m</a></div>
<div class="data-note">A working example of <a href="https://www.fatihguvenen.com/tiktak" target="_blank">TikTak Global Optimizer</a> in Matlab</div>
</div>
</li>

<li>
<div class="data-entry">
<div class="data-title">Board Connections, Firm Profitability, and Product Market Actions</div>
<div><em>(Gopalan, Li, &amp; Žaldokas, 2025)</em></div>
<div class="data-row"><span class="data-label">Code:</span> <a href="https://github.com/renping-li/renpingli.github.io/blob/master/files/ReusableFiles/fuzzy_firm_name_matching.py" target="_blank">fuzzy_firm_name_matching.py</a></div>
<div class="data-note">Matching between GS1 (UPC prefixes) and BoardEx by firm name</div>
</div>
</li>
</ol>
