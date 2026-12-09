# バナー素材と、使うときの決まりごと

他のサイトに「だまされる博物館」のバナーを置くための資料。
**この館の開発に参加しない人（別サイトを作っている人）向け。**

館そのものの引き継ぎは [HANDOFF.md](HANDOFF.md)、設計思想は [SPEC.md](SPEC.md)。

## リンク先

```
https://scam-museum.pages.dev
```

部屋ひとつを指したいときは、入室前の説明ページを直接指せる。

| 部屋 | URL |
|---|---|
| 第1展示室「海の向こうの恋人」国際ロマンス詐欺 | `/briefing/romance-investment` |
| 第2展示室「支えたい、という気持ち」同情と恋愛感情の搾取 | `/briefing/itadaki` |
| 第3展示室「あなたの口座が危ない」公的機関をかたる詐欺 | `/briefing/police-freeze` |
| 第4展示室「みんな、儲かっている」グループ投資詐欺 | `/briefing/group-investment` |

**体験本編（`/play/...`）を直接指さないこと。** 自分が誰で、いくら持っている
設定なのかが分からないまま会話の途中に落ちる。

## 素材（すべて公開配信中。コピーせず、このURLを参照してよい）

| 用途 | URL | 寸法 |
|---|---|---|
| Dr.バグ（全身・背景なし） | `https://scam-museum.pages.dev/assets/common/dr-bug.webp` | 274×380 webp |
| 既製バナー（SNSカード） | `https://scam-museum.pages.dev/ogp.png` | 1200×630 png |
| アイコン（顔だけ） | `https://scam-museum.pages.dev/icon-192.png` | 192×192 png |
| 同・小 | `https://scam-museum.pages.dev/icon-32.png` | 32×32 png |

`ogp.png` はSNSに貼ったときのカードとして作ってあるので、**16:9に近い横長の
枠にはそのまま置ける**。それ以外の形なら、下のHTMLで組むほうが崩れない。

アイコンは**顔だけ**を切り出してある。全身を小さく縮めると何が描いてあるか
分からなくなるが、顔だけなら「左右で違う」ことが小さくても読み取れる。

## Dr.バグについて

館の案内役。**顔の左半分は白衣の医師、右半分は別の誰か。**

この二面性は飾りではない。各展示室の詐欺師は全員、表の顔（善意・親切・恋心・正義）と
裏の顔（搾取）を持っている。館そのものが同じ構造を持っていないと、
「表の顔しか見せないものを疑う」という展示の主題を外観で裏切ることになる。

**切り抜いて顔の片側だけを使わないこと。** 二面性が消える。

## 配色（表の顔）

```css
--museum-bg:      #eaf5f1;  /* ペールミント。下地 */
--museum-paper:   #faf7ef;  /* 方眼紙。カードの下地 */
--museum-surface: #ffffff;  /* カルテ・パネル */
--museum-line:    #c5ddd5;  /* 罫線 */
--museum-text:    #123b36;  /* 深い青緑。黒よりやわらかい */
--museum-muted:   #4f6f69;  /* 小さい文字でも 4.5:1 を満たす濃さ */
--museum-accent:  #a83c0f;  /* ボタン・見出しの差し色 */
--museum-tape:    #fde68a;  /* 警告テープのパステルイエロー */
```

館には暗い「臨床モード」もあるが、**バナーは表の配色で作ること。**
初めて見る人に出すのは、清潔な実験室の顔のほう。

## 書体

| | |
|---|---|
| 見出し | Zen Kaku Gothic New（700 / 900） |
| 本文 | Noto Sans JP（400 / 700） |

どちらも Google Fonts にある。館の本体では**使う文字だけに絞って自前配信**して
いるが、よそのサイトでそこまでする必要はない。普通に読み込んでよい。

## 文面の決まりごと（これは守ってほしい）

1. **「お金は一円も減らない、体験型の展示」と必ず書く。**
   展示の中では数百万円が動く。実際の被害と取り違えられないようにするため
2. **被害者を責める書き方をしない。** 「騙される人が愚かなのではない。手口が
   人間の認知の穴を正確に突いている」がこの館の主張（SPEC §2.4）
3. **「詐欺に注意」の調子にしない。** 説教で人は変わらない、という前提で
   作っている。調子は**挑戦状**（「あの罠、たぶんあなたも見抜けません」）
4. 公的機関や実在の企業が関わっているように読める書き方をしない。
   個人が作った非公式の展示

### そのまま使える文言

```
だまされる博物館
ようこそ、安心して騙される場所へ。

詐欺の手口を、一円も失わずに体験できる展示です。
あの罠、たぶんあなたも見抜けません。
```

短いバナー向け：

```
あの罠、たぶんあなたも見抜けません。
― だまされる博物館（体験型の防犯展示・無料）
```

## 貼り付けて使えるバナー（HTML/CSS）

画像を新しく作らずに済む。文字がHTMLなので、拡大しても滲まず、読み上げも通る。

```html
<a class="museum-banner" href="https://scam-museum.pages.dev"
   target="_blank" rel="noopener">
  <img class="museum-banner__fig"
       src="https://scam-museum.pages.dev/assets/common/dr-bug.webp"
       width="274" height="380" loading="lazy"
       alt="">
  <span class="museum-banner__body">
    <span class="museum-banner__eyebrow">体験型の防犯展示・無料</span>
    <span class="museum-banner__title">だまされる博物館</span>
    <span class="museum-banner__lead">
      あの罠、たぶんあなたも見抜けません。<br>
      お金は一円も減りません。
    </span>
    <span class="museum-banner__cta">［ 入館する ］</span>
  </span>
</a>

<style>
.museum-banner{
  display:flex; align-items:center; gap:16px;
  max-width:720px; padding:18px 22px;
  background:#eaf5f1; border:2px solid #c5ddd5; border-radius:18px;
  color:#123b36; text-decoration:none;
  font-family:'Noto Sans JP',system-ui,sans-serif;
  transition:border-color .2s, transform .2s;
}
.museum-banner:hover{ border-color:#a83c0f; transform:translateY(-2px); }
.museum-banner__fig{ width:84px; height:auto; flex:0 0 auto; }
.museum-banner__body{ display:flex; flex-direction:column; gap:4px; min-width:0; }
.museum-banner__eyebrow{
  font-size:11px; letter-spacing:.14em; color:#4f6f69;
}
.museum-banner__title{
  font-family:'Zen Kaku Gothic New','Noto Sans JP',system-ui,sans-serif;
  font-weight:900; font-size:clamp(20px,4.4vw,26px); line-height:1.2;
}
.museum-banner__lead{ font-size:13px; line-height:1.85; color:#4f6f69; }
.museum-banner__cta{
  align-self:flex-start; margin-top:6px;
  padding:7px 16px; border-radius:999px;
  background:#a83c0f; color:#fff;
  font-weight:700; font-size:13px;
}
@media (max-width:480px){
  .museum-banner{ gap:12px; padding:14px 16px; }
  .museum-banner__fig{ width:62px; }
  .museum-banner__lead{ font-size:12px; }
}
</style>
```

`alt=""` にしてあるのは、すぐ隣に同じ内容の文字があるため。
読み上げで二重に読まれないようにしている。リンク全体が1つの読み上げ単位になる。

画像1枚で済ませたい枠なら、`ogp.png`（1200×630）をそのまま置いて
リンクを張ってもよい。その場合の `alt` は

```
だまされる博物館 ― 詐欺の手口を一円も失わずに体験できる防犯展示
```

## 置き場所について

**物件情報のページの本文中に差し込むより、サイドバーやフッター、
お知らせ欄のほうが合う。** 不動産の契約や送金に関わる文脈のすぐ横に
詐欺の話を置くと、自社の取引を疑わせる向きに読まれかねない。

逆に「お客様へのお知らせ」「防犯情報」のような枠なら、
管理会社が入居者・オーナーに注意喚起をしている形になり、筋が通る。
