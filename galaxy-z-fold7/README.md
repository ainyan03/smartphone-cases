# Galaxy Z Fold7 Hinge-Integrated Case (print-in-place)

[日本語は下にあります](#日本語)

A full-coverage case for the Galaxy Z Fold7. Both case halves and the hinge cover print in one go, already linked together — no assembly needed.
The camera guard and the MagSafe holder are separate parts, placed on the same plate inside the cover-screen window.

![Case on the phone](images/case-on-phone.jpg)

| Printed plate | Camera guard | Hinge side, closed | Hinge side, open |
|---|---|---|---|
| ![Printed plate](images/printed-plate.jpg) | ![Camera guard](images/camera-guard.jpg) | ![Hinge side, closed](images/hinge-closed.jpg) | ![Hinge side, open](images/hinge-open.jpg) |

![Plate layout](images/plate-layout.png)

## Files

| File | Contents |
|---|---|
| `3mf/galaxy-z-fold7-case-bambu.3mf` | Bambu Studio project: the whole case + camera guard + MagSafe holder (1.0) on one plate |
| `3mf/galaxy-z-fold7-case.3mf` | The same plate as a plain 3MF (for other slicers) |
| `stl/galaxy-z-fold7-<part>.stl` | Each part as STL |

## Printing
- **Print with 0.08 mm layers (0.08mm Extra Fine).** From v1.7 the hinge pins, their bearings and the speaker-hole bump are sized to 0.08 mm layers; v1.7 has not been tested with 0.20 mm layers. The Bambu Studio project is already set to 0.08mm Extra Fine; with other slicers, choose a 0.08 mm layer profile.
- Tested on a Bambu Lab P1S with PLA (0.08mm Extra Fine, other settings left at the default).
- About 2 h 20 min and 24 g of PLA.
- PETG worked with v1.6 and earlier (0.20 mm layers); it has not been tried with v1.7.
- TPU is not recommended: it is too soft, so the case bends and comes off the phone while unfolding.
- Print without changing the layout or settings. The hinge relies on precise gaps between parts; scaling or changing settings may stop it from moving.

## Parts
- `case-left` / `case-right`: the two case halves (the cover-screen side has an open window)
- `guard` / `link-left` / `link-right`: the hinge cover (prints attached to the case halves)
- `camera-guard`: a ring around the camera, tapered so it does not catch in a pocket. It prints upside down (the lens-side end on the bed). Insert it from the inside of the case, flange toward the phone.
  v1.4 changed the case, the hinge cover, the camera guard and the MagSafe holder together (thinner back plate); do not mix them with v1.3 or older parts.
- `magsafe-holder`: a thin part that fits the MagSafe opening and holds a magnet ring.
  v1.6 moved the MagSafe opening 0.5 mm away from the camera, enlarged the opening (60 mm), the ledge and the holder (63.2 mm), and made the holder flat (1.0 mm). The camera guard is 0.06 mm shorter on the MagSafe side. Use v1.6 parts together; do not mix them with v1.5 or older parts.
- v1.7 reshaped the hinge for 0.08 mm layers: stronger bearings for the hinge-cover pins (thicker walls and roof, so the layers bond better), pins aligned to the layers, more clearance around the pins and between the links and the hinge cover when fully open (so the hinge turns smoothly and stays open), and a speaker-hole bump shaped for 0.08 mm layers. The camera guard and the MagSafe holder are the same as v1.6 and can be used with a v1.7 case.

## Using the MagSafe holder
1. Put a MagSafe magnet ring sticker (about 55 mm OD, 45 mm ID, 0.5 mm thick) or a metal ring into the groove of the holder (the phone side).
   Rings up to 57.6 mm OD, at least 42.1 mm ID and up to 0.8 mm thick fit.
2. With the groove facing the phone, set the holder into the MagSafe opening from the inside of the case, lining up the three notches on its rim with the three keys of the opening. The keys keep it from rotating.
3. Once the phone is in, the magnet ring is held between the phone and the holder — no glue needed.

The outer face of the holder sits about 0.4 mm below the case surface, so the charger nests into it.

## License
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/)

---

## 日本語

Galaxy Z Fold7 用の全面ケースです。左右のケースとヒンジの保護部を、つながった状態のまま 1 回で刷ります (組み立て不要)。
カメラガードと MagSafe ホルダーは別部品で、同じ造形板の外画面の窓の中に並べてあります (写真と配置の図は上にあります)。

### ファイル

| ファイル | 中身 |
|---|---|
| `3mf/galaxy-z-fold7-case-bambu.3mf` | Bambu Studio のプロジェクト: ケース一式 + カメラガード + MagSafe ホルダー (1.0) を 1 枚に |
| `3mf/galaxy-z-fold7-case.3mf` | 同じ造形板の汎用の 3MF (他のスライサー向け) |
| `stl/galaxy-z-fold7-<部品>.stl` | 部品ごとの STL |

### 印刷
- **積層 0.08 mm (0.08mm Extra Fine) で刷ってください。** v1.7 から、ヒンジの軸・軸受けとスピーカー孔の突起の寸法を 0.08 mm の積層に合わせています。v1.7 は 0.20 mm の積層では試していません。Bambu Studio のプロジェクトは 0.08mm Extra Fine に設定済みです。他のスライサーでは 0.08 mm の積層の設定を選んでください。
- Bambu Lab P1S・PLA で確認済み (0.08mm Extra Fine、ほかの設定は既定のまま)。
- 約 2 時間 20 分・PLA 約 24 g。
- PETG は v1.6 以前 (積層 0.20 mm) で使えました。v1.7 では試していません。
- TPU はお勧めしません。柔らかすぎて、開くときにケースが撓み、端末から外れます。
- 配置と設定を変えずに刷ってください。ヒンジは部品どうしの隙間を前提にした形なので、拡大縮小・設定の変更で動かなくなることがあります。

### 部品
- `case-left` / `case-right`: 左右のケース (外画面の側は窓が開いています)
- `guard` / `link-left` / `link-right`: ヒンジの保護部 (ケースとつながったまま刷れます)
- `camera-guard`: カメラのまわりを囲む筒。ポケットで引っ掛からないよう、外面を先細りにしてあります。逆さ (レンズの側の端を造形面) に刷ります。つばを端末の側にして、ケースの内側からはめます。
  v1.4 でケース・ヒンジの保護部・カメラガード・MagSafe ホルダーを一緒に変えた (背板を薄くした) ので、v1.3 以前の部品と混ぜないでください。
- `magsafe-holder`: MagSafe の穴にはめる薄い部品。磁石板を入れて使います。
  v1.6 で、MagSafe の穴をカメラから 0.5 離し、穴 (直径 60)・棚とホルダー (直径 63.2) を大きくし、ホルダーを平らな 1.0 にしました。カメラガードは MagSafe の側の端が 0.06 短くなっています。v1.6 の部品どうしで使い、v1.5 以前の部品と混ぜないでください。
- v1.7 で、ヒンジを 0.08 mm の積層に合わせました。ヒンジの保護部の軸受けを丈夫に (壁と天井を厚くして層どうしの定着を増やす)、軸を層の境目に合わせ、軸のまわりと全開のリンクと保護部の間の隙間を広げ (回りを滑らかに、全開で戻らないように)、スピーカー孔の突起を 0.08 mm の積層に合わせた形にしました。カメラガードと MagSafe ホルダーは v1.6 と同じで、v1.7 のケースにも使えます。

### MagSafe ホルダーの使い方
1. 市販の MagSafe 用の磁石板 (リング状、外径 55・内径 45・厚み 0.5 程度) や金属リングを、ホルダーの溝 (端末の側) に入れます。
   外径 57.6 以下・内径 42.1 以上・厚み 0.8 以下の板が入ります。
2. 溝を端末の側に向けて、ホルダーの縁の 3 か所の切り欠きを穴の 3 か所のキーに合わせ、ケースの内側からはめます。キーで回りません。
3. 端末を入れると、磁石板は端末とホルダーに挟まれて固定されます (接着不要)。

ホルダーの外面はケースの外面から約 0.4 引っ込み、充電器がはまり込みます。

### ライセンス
[CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/deed.ja)
