Welcome to the diy-controller wiki!

## Supported Titles

- [ ] DiRT Rally (may be ok)
- [x] DiRT Rally 2.0
- [x] EA Sports WRC
- [ ] V-Rally 4 (may be ok)
- [x] WRC 9
- [ ] WRC 10 (may be ok)
- [x] WRC Generations
- [x] Assetto Corsa
- [x] Assetto Corsa Competizione
- [x] Assetto Corsa Rally
- [x] rFactor2
- [x] F1 2022
- [ ] F1 2023 (may be ok)
- [ ] F1 2024 (may be ok)
- [ ] F1 2025/26 (may be ok)

## Untested Titles

- [ ] KartKraft
- [ ] Euro Track Simulator 2
- [ ] Forza Horizon 4/5/6

## Unsupported Titles

- Automobilista2
- RaceRoom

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
