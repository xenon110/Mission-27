<h2><a href="https://codeforces.com/contest/2286/problem/G" target="_blank" rel="noopener noreferrer">2286G — Cover it!</a></h2>

| | |
|---|---|
| **Difficulty** | Unrated |
| **Language** | Kotlin 1.7 |
| **Verdict** | ✅ Accepted |
| **Problem Link** | [Codeforces 2286G](https://codeforces.com/contest/2286/problem/G) |

## Topics
_No tags available_

---

## Problem Statement

<div class="header"><div class="title">G. Cover it!</div><div id="cf-note-wrapper" style="display: flex; align-items: center; justify-content: center; margin-top: 10px; width: 100%;"><button class="cf-ext-note-btn" style="border: 1px solid rgba(120, 120, 120, 0.25); background: rgba(255, 255, 255, 0.7); backdrop-filter: blur(8px); border-radius: 999px; padding: 7px 15px; font-size: 13px; cursor: pointer; color: rgb(51, 51, 51); box-shadow: rgba(0, 0, 0, 0.05) 0px 2px 10px;">📝 Add Note</button></div><div class="cf-ext-note-box" style="display: none; width: min(560px, 92%); margin: 14px auto 0px; padding: 14px; border-radius: 18px; border: 1px solid rgba(120, 120, 120, 0.18); background: rgba(255, 255, 255, 0.63); backdrop-filter: blur(10px); box-shadow: rgba(0, 0, 0, 0.05) 0px 8px 24px;"><textarea placeholder="Write your note..." class="cf-ext-note-textarea" style="width: 100%; min-height: 150px; resize: vertical; padding: 12px; box-sizing: border-box; border-radius: 14px; border: 1px solid rgba(120, 120, 120, 0.2); background: rgba(255, 255, 255, 0.75); font-size: 14px; outline: none;"></textarea><div style="display: flex; justify-content: flex-end; gap: 8px; margin-top: 10px;"><button class="cf-ext-note-btn cf-ext-note-btn-action" style="border: 1px solid rgba(120, 120, 120, 0.2); background: rgba(255, 255, 255, 0.72); border-radius: 999px; padding: 7px 14px; cursor: pointer; font-size: 13px; color: rgb(34, 34, 34); backdrop-filter: blur(8px);">Save</button><button class="cf-ext-note-btn cf-ext-note-btn-danger" style="border: 1px solid rgba(120, 120, 120, 0.2); background: rgba(255, 240, 240, 0.75); border-radius: 999px; padding: 7px 14px; cursor: pointer; font-size: 13px; color: rgb(176, 0, 32); backdrop-filter: blur(8px);">Delete</button></div></div><div class="time-limit"><div class="property-title">time limit per test</div>2 seconds</div><div class="memory-limit"><div class="property-title">memory limit per test</div>256 megabytes</div><div class="input-file input-standard"><div class="property-title">input</div>standard input</div><div class="output-file output-standard"><div class="property-title">output</div>standard output</div></div><div><p>You are given an undirected unweighted connected graph consisting of $$$n$$$ vertices and $$$m$$$ edges. It is guaranteed that there are no self-loops or multiple edges in the given graph.</p><p>Your task is to choose <span class="tex-font-style-bf">at most</span> $$$\lfloor\frac{n}{2}\rfloor$$$ vertices in this graph so <span class="tex-font-style-bf">each</span> unchosen vertex is adjacent (in other words, connected by an edge) to at least one of chosen vertices.</p><p>It is guaranteed that the answer exists. If there are multiple answers, you can print any.</p><p>You will be given multiple independent queries to answer.</p></div><div class="input-specification"><div class="section-title">Input</div><p>The first line contains a single integer $$$t$$$ ($$$1 \le t \le 2 \cdot 10^5$$$) — the number of queries.</p><p>Then $$$t$$$ queries follow.</p><p>The first line of each query contains two integers $$$n$$$ and $$$m$$$ ($$$2 \le n \le 2 \cdot 10^5$$$, $$$n - 1 \le m \le min(2 \cdot 10^5, \frac{n(n-1)}{2})$$$) — the number of vertices and the number of edges, respectively.</p><p>The following $$$m$$$ lines denote edges: edge $$$i$$$ is represented by a pair of integers $$$v_i$$$, $$$u_i$$$ ($$$1 \le v_i, u_i \le n$$$, $$$u_i \ne v_i$$$), which are the indices of vertices connected by the edge.</p><p>There are no self-loops or multiple edges in the given graph, i. e. for each pair ($$$v_i, u_i$$$) there are no other pairs ($$$v_i, u_i$$$) or ($$$u_i, v_i$$$) in the list of edges, and for each pair ($$$v_i, u_i$$$) the condition $$$v_i \ne u_i$$$ is satisfied. It is guaranteed that the given graph is <span class="tex-font-style-bf">connected</span>.</p><p>It is guaranteed that $$$\sum m \le 2 \cdot 10^5$$$ over all queries.</p></div><div class="output-specification"><div class="section-title">Output</div><p>For each query print two lines.</p><p>In the first line print $$$k$$$ ($$$1 \le \lfloor\frac{n}{2}\rfloor$$$) — the number of chosen vertices.</p><p>In the second line print $$$k$$$ <span class="tex-font-style-bf">distinct</span> integers $$$c_1, c_2, \dots, c_k$$$ in any order, where $$$c_i$$$ is the index of the $$$i$$$-th chosen vertex.</p><p>It is guaranteed that the answer exists. If there are multiple answers, you can print any.</p></div><div class="sample-tests"><div class="section-title">Example</div><div class="sample-test"><div class="input"><div class="title">Input<div title="Copy" data-clipboard-target="#id0014126073381588267" id="id007947176913375119" class="input-output-copier">Copy</div></div><pre id="id0014126073381588267">2
4 6
1 2
1 3
1 4
2 3
2 4
3 4
6 8
2 5
5 4
4 3
4 1
1 3
2 3
2 6
5 6
</pre></div><div class="output"><div class="title">Output<div title="Copy" data-clipboard-target="#id005750183409530677" id="id008403027821124498" class="input-output-copier">Copy</div></div><pre id="id005750183409530677">2
1 3
3
4 3 6
</pre></div></div></div><div class="note"><div class="section-title">Note</div><p>In the first query any vertex or any pair of vertices will suffice.</p><center> <img class="tex-graphics" src="https://espresso.codeforces.com/21a41ff2a5c3b5cbdf9862443dce8b7be9228b4d.png" style="max-width: 100.0%;max-height: 100.0%;"> </center><p>Note that you don't have to minimize the number of chosen vertices. In the second query two vertices can be enough (vertices $$$2$$$ and $$$4$$$) but three is also ok.</p><center> <img class="tex-graphics" src="https://espresso.codeforces.com/0cf2a7649e6c2874e35aa8bc118dc06c0d99f72f.png" style="max-width: 100.0%;max-height: 100.0%;"> </center></div>