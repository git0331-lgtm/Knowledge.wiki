<pre>
★コンポーネント（パッケージを分類したグループ）
主に「DFSG適合性」・「Debian distribution」の2軸で分類

                   | DFSG |　   Debian distribution　｜    保守     |  意味
Main                  ○                 ○
contrib               ○                 ×
non-free              ×                 ×
non-free-firmware    ○/×                ×

★main
機能するためにmain外のソフトウェアを必要としない

★contrib
機能するためにmain外のソフトウェアを必要とする

★non-free
ソースコード利用・改変・再配布・用途に制限がある
特許など法的問題がある

★non-free-firmware
ハードウェアを初期化・利用・更新するために必要な非フリーのファームウェアを主に収録する
DFSGに適合しない場合がある（ソースコードが提供されない・改変制限がある）

※ 2022年にISO・Liveイメージに非フリーファームウェアを含めることが決定
※ インストール用ISOに必要なファームウェアを含めてもよいという方針（今）
※ Wi-Fiが動かない → Wi-Fiのファームウェアがnon-free（昔）・non-free-firmware（今）

※フリーソフトウェア
※DFSG（Debian Free Software Guidline）に適合するパッケージのことを指している

※お金を取ること自体はDFSG違反ではない
① 0円、ソース公開、改変可能、再配布可能
   → DFSG適合
   → mainに入れる可能性がある

② 0円、でもソース非公開・改変禁止
   → DFSG不適合
   → non-freeになり得る

③ 商用利用禁止
   → DFSG不適合
   → non-freeになり得る

④ お金を取って販売されているが、
   DFSG上の利用・改変・再配布の自由を満たす
   → 「有料だからnon-free」とはならない

</pre>

<pre>
★DFSG（Debian Free Software Guideline）
Debianがどのようなソフトウェアを「フリーソフトウェア」と認めるかを定めた10項目の基準（ガイドライン）
ソフトウェアライセンスがDFSGを満たし、Debian本体（main）に含めることができるかを判断するために使用
https://www.debian.org/social_contract.ja.html#guidelines
</pre>