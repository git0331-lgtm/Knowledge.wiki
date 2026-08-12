<pre>
★コンポーネント（パッケージを分類したグループ）
主にDFSG適合性や依存関係で分類

main　　 - 完全にフリーソフトウェア・正式なDebian（bash・gcc・vim）
contrib　- ソフトウェア自体はフリーソフトウェアだが動作には非フリーソフトウェア要素がある（steam）
non-free - 完全に非フリーソフトウェア（Google Chrome・NVIDIA Driver）

★main
パッケージ自体
DFSG適合（フリー）

DFSGに適合するパッケージ
Debianが「自由なソフトウェア」と認める
依存先がmainの中だけであり、mainの中のソフトウェアで動作・ビルドできる

★contrib
パッケージ自体
DFSG適合（フリー）

しかひ、自分自身はフリーだが、mainだけでは完結できないパッケージ
Debianのリポジトリにないソフトが必要
そのためmainには入れられない

自身はフリーだがcontrib/non-free/外部ソフト等に依存
non-freeなプログラムを必要とするフリーなパッケージ
non-freeプログラム用のフリーなラッパー・補助ツール
など

★non-free
パッケージ自体
DFSGに適合しない（非フリー）

ソースコード利用・改変・再配布・用途に制限
特許など法的な問題がある
など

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

※ 公式メディアにはファームウェアを入れることがある
※ Wi-Fiが動かない → Wi-Fiのファームウェアがnon-free（昔）
※ インストール用ISOに必要なファームウェアを含めてもよいという方針（今）
</pre>

<pre>
★DFSG（Debian Free Software Guideline）
Debianがどのようなソフトウェアを「フリーソフトウェア」と認めるかを定めた10項目の基準（ガイドライン）
ソフトウェアライセンスがDFSGを満たし、Debian本体（main）に含めることができるかを判断するために使用
https://www.debian.org/social_contract.ja.html#guidelines
</pre>