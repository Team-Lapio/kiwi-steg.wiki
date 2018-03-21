## Colour Inversion (XOR)
Transform.java:48
```java
private void inversion() {
	this.transform = new BufferedImage(this.originalImage.getWidth(), this.originalImage.getHeight(), 1);
	for (int i = 0; i < this.originalImage.getWidth(); ++i) {
		for (int j = 0; j < this.originalImage.getHeight(); ++j) {
			int col = 0;
			final int fcol = this.originalImage.getRGB(i, j);
			col = (fcol ^ 0xFFFFFF);
			this.transform.setRGB(i, j, col);
		}
	}
}
```
1. (i, j) = (s_width, s_height)
2. fcol = getRGB(i,j)
3. col = fcol ^ 0xFFFFFF
4. setRGB(i,j,col)

완전 보색처럼 됨
#DD0000 (빨강) => #22FFFF (하늘)

## Transfrombit
Transform.java:19
```java
private void transfrombit(final int d) {
	this.transform = new BufferedImage(this.originalImage.getWidth(), this.originalImage.getHeight(), 1);
	for (int i = 0; i < this.originalImage.getWidth(); ++i) {
		for (int j = 0; j < this.originalImage.getHeight(); ++j) {
			int col = 0;
			final int fcol = this.originalImage.getRGB(i, j);
			if ((fcol >>> d & 0x1) > 0) {            # >>> = unsigned right bit-shift operator
				col = 16777215;
			}
			this.transform.setRGB(i, j, col);
		}
	}
}
```
1. (i,j) = (s_width, s_height)
2. fcol = getRGB(i,j)
3. (fcol >>> d & 0x1)
	1. X > 0 이면 col = 16777215 = #FFFFFF (하얀색) 
	2. X <= 0 이면 그대로 col = 0 (검정색)

함수 입력값 d는 ARGB값에서 검사할 비트를 명시한다. 31이면 Alpha 최상위 비트, 25면 Red 최상위 비트 이런 식으로...

해당 비트가 1이면 하얀색, 0이면 검정색으로 색칠한다. ARGB 각 레이어가 어떻게 생겼는지 파악할 수 있다.

## Transmask
```java
private void transmask(final int mask) {
	this.transform = new BufferedImage(this.originalImage.getWidth(), this.originalImage.getHeight(), 1);
	for (int i = 0; i < this.originalImage.getWidth(); ++i) {
		for (int j = 0; j < this.originalImage.getHeight(); ++j) {
			int col = 0;
			final int fcol = this.originalImage.getRGB(i, j);
			col = (fcol & mask);
			if (col > 16777215 || col < 0) {
				col >>>= 8;
			}
			this.transform.setRGB(i, j, col);
		}
	}
}
```
1. (i,j) = (s_width, s_height)
2. fcol = getRGB(i,j)
3. col = fcol & mask


## Graybits
```java
private void graybits() {
	this.transform = new BufferedImage(this.originalImage.getWidth(), this.originalImage.getHeight(), 1);
	for (int i = 0; i < this.originalImage.getWidth(); ++i) {
		for (int j = 0; j < this.originalImage.getHeight(); ++j) {
			int col = 0;
			final int fcol = this.originalImage.getRGB(i, j);
			if ((fcol & 0xFF) == (fcol & 0xFF00) >> 8 && (fcol & 0xFF) == (fcol & 0xFF0000) >> 16) {
				col = 16777215;
			}
			this.transform.setRGB(i, j, col);
		}
	}
}
```
1. (i,j) = (s_width, s_height)
2. fcol = getRGB(i,j)
3. (fcol & 0xFF) == (fcol & 0xFF00) >> 8 && (fcol & 0xFF) == (fcol & 0xFF0000) >> 16
    1. Green값과 Blue 값이 같고, Red값과 Green 값이 같은지 비교
    2. 같으면 col = 16777215 (하양)
    3. 다르면 그대로 col = 0 (검정)

결국엔 Red, Green, Blue 값이 모두 같을 때만 하얗게 색칠한다고 생각하면 된다.