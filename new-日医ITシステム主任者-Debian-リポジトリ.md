<pre>
★コンポーネント（パッケージを分類したグループ）
主に「DFSG適合性」・「Debian distribution」の観点で分類

                    | DFSG | Debian distribution |          通常保守          |   セキュリティサポート   |
main                   ○            ○                  各パッケージのメンテナ       Debian Security Team
contrib                ○            ×                  各パッケージのメンテナ               ×
non-free               ×            ×                  各パッケージのメンテナ               ×
non-free-firmware      ×            ×                  各パッケージのメンテナ               ×

※ contrib / non-free / non-free-firmware は
   Debian Security Teamによる公式セキュリティサポート対象外

※ ただし、セキュリティ問題を修正可能で、パッケージメンテナ等が正しい修正版を提供した場合
   Debian Security Teamがその更新を処理し、Security Advisoryを公開することがある（順序逆）

★main
機能するためにmain外のソフトウェアを必要としない

★contrib
機能するためにmain外のソフトウェアを必要とする

★non-free
ソースコード利用・改変・再配布・用途に制限がある
特許など法的問題がある

★non-free-firmware
主にハードウェアを初期化・利用・更新するために必要な非フリーのファームウェアを収録

※ 2022年にISO・Liveイメージに非フリーファームウェアを含めることが決定
※ インストール用ISOに必要なファームウェアを含めてもよいという方針（今）
※ Wi-Fiが動かない → Wi-Fiのファームウェアがnon-free（昔）・non-free-firmware（今）
</pre>

<pre>

★フリーソフトウェア
DFSG（Debian Free Software Guidline）に適合するパッケージ

★DFSG（Debian Free Software Guideline）
https://www.debian.org/social_contract.ja.html#guidelines

Debianがどのようなソフトウェアを「フリーソフトウェア」と認めるかを定めた10項目の基準（ガイドライン）
ソフトウェアライセンスがDFSGを満たし、Debian本体（main）に含めることができるかを判断するために使用

※有料であることが非DFSGではない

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