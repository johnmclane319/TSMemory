# TSMemory ver0.4.0.1
<strong>　　　　　～準備中～　　　　</strong><br>
~~【AviUtl2で利用される方はこちら】<br>
<strong><a href="https://github.com/BrigandfriendKT/TSMemoryNeo">TSMemoryNeo</a> (TSMemoryの後継ソフト）</strong><br>~~

---


**TSMemory ver0.4.0.1（最終版）** <br>

地上波、BS/CS、スカパープレミアム、４Kのみキャプチャー可能<br>
（８K放送のみキャプチャー不可）<br>

<a href="https://github.com/norick-works/TSMemory-Kai">前バージョン</a>を元に改修。<br>

TSMemoryがmpeg2-tsのみの対応だったがH264、H265も読み込めるように改修(理論上８Kも読み込める）<br>
~~非プログラマーにつきClaudeおよびGPTを駆使しての改修。~~ <br>
~~そのためバグも出てくると思いますが、TVTestについて語るスレもしくはXまでご連絡ください。~~ <br>


---
**要対応**

AviUtlを起動して下記３つを対応をする。

- [x] [入力プラグイン優先度の設定]からL-SMASH Works File Readerを一番上に設定します。
 
- [x] [入力プラグインの設定] → [L-SMASH Works File Readerの設定]から[threads]1<br>
      [seek mode]unsafe<br>
      [Cashe directory path]%TEMP%\　に設定します。
  
- [x] [システムの設定] から[最大画像サイズ]3840x2160、[Large Address Aware]有効　に設定します。
---


【注意】<br>
このバージョンからL-SMASHを利用のため事前に導入をお願いします。<br>
利用中のtvtestに対して同じbitでビルドをお願いします。<br>
既に利用されてる方はTSMemory.tvtpとCaptureUtil.aufの差し替えだけで問題ないはずです。<br>

【変更点】<br>
TVTestsrcからL-SMASHを利用（H264およびH265に対応すべく）<br>
（ソースの修正箇所：tsselector.h  tsslector.cpp  tsmemory.cpp)<br>

【削除】<br>
TVtestsrc<br>

~~最後に...~~ <br>
~~８Kのキャプチャーについて~~ <br>
~~AviUtl32bitでは最大画像サイズを指定してもエラーにて表示できず、~~ <br>
~~またAviUtlExEdit2では既存のものでは未対応のため大幅な改修が必要。~~ <br><br>

AviUtl2に対応した後継ソフトを公開しました。<br>
<u><a href="https://github.com/BrigandfriendKT/TSMemoryNeo">**TSMemoryNeo**</a></u>
