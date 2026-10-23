Welcome to the diy-controller wiki!

## Supported Titles

- [ ] DiRT Rally (may be ok)
- [x] DiRT Rally 2.0
- [x] EA Sports WRC
- [x] V-Rally 4
- [x] WRC 9
- [x] WRC 10
- [x] WRC Generations
- [x] Assetto Corsa
- [x] Assetto Corsa Competizione
- [x] Assetto Corsa Rally
- [x] Assetto Corsa Evo
- [x] rFactor2
- [x] F1 2022
- [ ] F1 2023 (may be ok)
- [ ] F1 2024 (may be ok)
- [ ] F1 2025/26 (may be ok)
- [x] Euro Track Simulator 2
- [x] Rush Rally 3 (demo)
- [x] KartKraft
- [x] GRID Legends
- [x] BeamNG.drive

## Untested Titles

- [ ] Forza Horizon 4/5/6

## Unsupported Titles

- Automobilista2
- RaceRoom
- The Crew Mortorfest

## rFactor2

- Sine振動のオフセットで振動を表現するというレアケース
- SineのPeriodic設定はゼロ設定という・・・
- オフセットを計算式の別項に移動することで対応
  - 旧： Gain × (WaveGen + Offset)
  - 現： Gain × WaveGen + Offset

## Automobilista2
```
Setup: tp:161　rq:1　id:2　wv:0x7　ln:5
Rx:0c04
Rx:0c03
Rx:0dff
Rx:0c02
Rx:0c04
Rx:0c04
Rx:0c03
Rx:0dff
Rx:0c04
Rx:0dff
Rx:0c04
```
で以後パケットが来ない。
- PIDとしての認識はある
- 動作対象デバイスとしてはあきらめた？

# RaceRoom

- Key Binding 設定に反応が無い（認識はあるが、読み取っていない？）
- 一般Joystickなどのバインディングをもとに設定ファイルを自作する必要がある？

# Euro Track Simulator 2

- 割り当てがゲーム内UIで失敗した
- 設定ファイル編集でFIXした（RX->Xに書き換え）
- 複合的に変化する入力のどれに反応するのかは実装次第っぽい

# Rush Rally 3

- 割り当て困難
- 割り当て時、多くの操作値をニュートラルないしゼロにする必要あり
- あと複数デバイスを同時に利用はできない

# The Crew Mortorfest

- ファームウェアがクラッシュしている
- ファームに潜在バグがありそう
- 今までと違うコマンドが来てそう