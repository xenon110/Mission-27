<h2><a href="https://codeforces.com/contest/2286/problem/B" target="_blank" rel="noopener noreferrer">2286B — Diverse Strings</a></h2>

| | |
|---|---|
| **Difficulty** | Unrated |
| **Language** | Kotlin 1.7 |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [Codeforces 2286B](https://codeforces.com/contest/2286/problem/B) |

## Topics
_No tags available_

---

## Problem Statement

<div class="header"><div class="title">B. Diverse Strings</div><div id="cf-note-wrapper" style="display: flex; align-items: center; justify-content: center; margin-top: 10px; width: 100%;"><button class="cf-ext-note-btn" style="border: 1px solid rgba(120, 120, 120, 0.25); background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(8px); border-radius: 999px; padding: 7px 15px; font-size: 13px; cursor: pointer; color: rgb(51, 51, 51); box-shadow: rgba(0, 0, 0, 0.05) 0px 2px 10px;">📝 Add Note</button></div><div class="cf-ext-note-box" style="display: none; width: min(560px, 92%); margin: 14px auto 0px; padding: 14px; border-radius: 18px; border: 1px solid rgba(120, 120, 120, 0.18); background: rgba(255, 255, 255, 0.63); backdrop-filter: blur(10px); box-shadow: rgba(0, 0, 0, 0.05) 0px 8px 24px;"><textarea placeholder="Write your note..." class="cf-ext-note-textarea" style="width: 100%; min-height: 150px; resize: vertical; padding: 12px; box-sizing: border-box; border-radius: 14px; border: 1px solid rgba(120, 120, 120, 0.2); background: rgba(255, 255, 255, 0.75); font-size: 14px; outline: none;"></textarea><div style="display: flex; justify-content: flex-end; gap: 8px; margin-top: 10px;"><button class="cf-ext-note-btn cf-ext-note-btn-action" style="border: 1px solid rgba(120, 120, 120, 0.2); background: rgba(255, 255, 255, 0.72); border-radius: 999px; padding: 7px 14px; cursor: pointer; font-size: 13px; color: rgb(34, 34, 34); backdrop-filter: blur(8px);">Save</button><button class="cf-ext-note-btn cf-ext-note-btn-danger" style="border: 1px solid rgba(120, 120, 120, 0.2); background: rgba(255, 240, 240, 0.75); border-radius: 999px; padding: 7px 14px; cursor: pointer; font-size: 13px; color: rgb(176, 0, 32); backdrop-filter: blur(8px);">Delete</button></div></div><div class="time-limit"><div class="property-title">time limit per test</div>1 second</div><div class="memory-limit"><div class="property-title">memory limit per test</div>256 megabytes</div><div class="input-file input-standard"><div class="property-title">input</div>standard input</div><div class="output-file output-standard"><div class="property-title">output</div>standard output</div></div><div><p>A string is called <span class="tex-font-style-it">diverse</span> if it contains consecutive (adjacent) letters of the Latin alphabet and each letter occurs exactly once. For example, the following strings are diverse: "<span class="tex-font-style-tt">fced</span>", "<span class="tex-font-style-tt">xyz</span>", "<span class="tex-font-style-tt">r</span>" and "<span class="tex-font-style-tt">dabcef</span>". The following string are <span class="tex-font-style-bf">not</span> diverse: "<span class="tex-font-style-tt">az</span>", "<span class="tex-font-style-tt">aa</span>", "<span class="tex-font-style-tt">bad</span>" and "<span class="tex-font-style-tt">babc</span>". Note that the letters '<span class="tex-font-style-tt">a</span>' and '<span class="tex-font-style-tt">z</span>' are not adjacent.</p><p>Formally, consider positions of all letters in the string in the alphabet. These positions should form contiguous segment, i.e. they should come one by one without any gaps. And all letters in the string should be distinct (duplicates are not allowed).</p><p>You are given a sequence of strings. For each string, if it is diverse, print "<span class="tex-font-style-tt">Yes</span>". Otherwise, print "<span class="tex-font-style-tt">No</span>".</p></div><div class="input-specification"><div class="section-title">Input</div><p>The first line contains integer $$$n$$$ ($$$1 \le n \le 100$$$), denoting the number of strings to process. The following $$$n$$$ lines contains strings, one string per line. Each string contains only lowercase Latin letters, its length is between $$$1$$$ and $$$100$$$, inclusive.</p></div><div class="output-specification"><div class="section-title">Output</div><p>Print $$$n$$$ lines, one line per a string in the input. The line should contain "<span class="tex-font-style-tt">Yes</span>" if the corresponding string is diverse and "<span class="tex-font-style-tt">No</span>" if the corresponding string is not diverse. You can print each letter in any case (upper or lower). For example, "<span class="tex-font-style-tt">YeS</span>", "<span class="tex-font-style-tt">no</span>" and "<span class="tex-font-style-tt">yES</span>" are all acceptable.</p></div><div class="sample-tests"><div class="section-title">Example</div><div class="sample-test"><div class="input"><div class="title">Input<div title="Copy" data-clipboard-target="#id009546592231878669" id="id0009994817430177683" class="input-output-copier">Copy</div></div><pre id="id009546592231878669">8
fced
xyz
r
dabcef
az
aa
bad
babc
</pre></div><div class="output"><div class="title">Output<div title="Copy" data-clipboard-target="#id0014228776108329655" id="id0020619061725277632" class="input-output-copier">Copy</div></div><pre id="id0014228776108329655">Yes
Yes
Yes
Yes
No
No
No
No
</pre></div></div></div>