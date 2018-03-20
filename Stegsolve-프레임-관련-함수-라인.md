# Stegsolve
`Stegsolve`에서 프레임 전환과 관련된 함수의 위치를 임시 방편으로 정리해놓았습니다.
***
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
- 15 line Transform
	- 27 line (transfrombit)
	- 44 line (transmask)
	- 62 line (inversion)
	- 76 line (graybits)
	- 166 line (calcTrans)
	- 299 line (back)
	- 308 line (forward)
	- 317 line (getText)