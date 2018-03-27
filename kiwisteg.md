# 기능

## 기본 UI

![하경이의디자인](https://github.com/Team-Lapio/kiwi-steg/raw/master/UI_v0.png)

- 분석할 파일을 OpenFileDialog에서 선택한다.
- 선택한 파일을 화면에 띄운다.
- 이동 버튼을 누르면 변환된 이미지를 띄운다.

## 이미지 변환

### [Graybits](https://github.com/Team-Lapio/kiwi-steg/wiki/Transform-Operation#graybits)

선택한 이미지를 Graybit 이미지로 변환한다. [Graybit 연산](https://github.com/Team-Lapio/kiwi-steg/wiki/Transform-Operation#graybits)

### [Transformbit](https://github.com/Team-Lapio/kiwi-steg/wiki/Transform-Operation#transfrombit)
- 이미지 레이어의 각 비트에 따라 흑, 백으로 표시한다.
```
           3          2          1          0
bitpos    10987654 32109876 54321098 76543210
------   +--------+--------+--------+--------+
bits     |AAAAAAAA|RRRRRRRR|GGGGGGGG|BBBBBBBB|
                        ^
해당 비트가 1이면 해당 픽셀을 0xFFFFFF (흰색), 0이면 0x000000 (검정)으로 픽셀값을 바꾼다.
```

### [Transmask](https://github.com/Team-Lapio/kiwi-steg/wiki/Transform-Operation#transmask)

- 이미지에 마스크 연산을 해 특정 레이어 값만 표시한다.
```
           3          2          1          0
bitpos    10987654 32109876 54321098 76543210
------   +--------+--------+--------+--------+
bits     |AAAAAAAA|RRRRRRRR|GGGGGGGG|BBBBBBBB|
                   ^^^^^^^^
Red 레이어 값만 살리고 Alpha, Green, Blue 레이어의 값을 0으로 바꾼다. Bitmask 연산으로 간단하게 할 수.. 있었다.
```

### [XOR Inversion](https://github.com/Team-Lapio/kiwi-steg/wiki/Transform-Operation#colour-inversion-xor)

- 각 픽셀 값에 0xFF를 XOR한다. 완전 보색이 나온다.