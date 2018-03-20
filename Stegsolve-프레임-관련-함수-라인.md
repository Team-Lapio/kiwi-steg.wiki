# Stegsolve
`Stegsolve`에서 프레임 전환과 관련된 함수의 위치를 임시 방편으로 정리해놓았습니다.
***
### Combiner.class
- 60 line (initComponents)
	- 98 line (backwardButtonActionPerformed)
	- 105 line (forwardButtonActionPerformed)

### CombineTransform.class
- 24 line (calcInterlace)
- 59 line (calcTrans)
- 95 line (back)
- 104 line (forward)
- **113 line (comb)**
- 190 line (getText)

### FrameBrowser.class
- 44 line (backButtonPress)
- 49 line (forwardButtonPress)

### FrameBrowser.java
- 114 line (initComponents)
	- 165 line (backButtonPress)
	- 175 line (backwardButtonActionPerformed)
	- 184 line (forwardButtonPress)
	- 194 line (forwardButtonActionPerformed)

### StegSolve.class
- 192 line (backwardButtonActionPerformed)
- 199 line (forwardButtonActionPerformed)

### Transform.class
- 15 line (Transform)
	- 27 line (transfrombit)
	- 44 line (transmask)
	- 62 line (inversion)
	- 76 line (graybits)
	- 166 line (calcTrans)
	- 299 line (back)
	- 308 line (forward)
	- 317 line (getText)

***
## Frame Number

`fnum`(프레임 넘버)의 값에 적용되는 이미지 정보입니다.

* 0 - 원본 이미지
* 1 - 색 반전
* 2 ~ 9 - alpha planes
* 10 ~ 17 - Red planes
* 18 ~ 25 - Green planes
* 26 ~ 33 - Blue planes
* 34 - Full alpha
* 35 - Full red
* 36 - Full green
* 37 - Full blue
* 38 - 랜덤 1
* 39 - 랜덤 2
* 40 - 랜덤 3
* 41 - gray bits