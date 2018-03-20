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

#### Reference
- [getRGB(), setRGB() Documentation, ORACLE](https://docs.oracle.com/javase/7/docs/api/java/awt/image/BufferedImage.html#getRGB(int,%20int))

## Transfrombit() 좀 철자가 이상하다 느껴지지만 패스
Transform.java:19
```java
private void transfrombit(final int d) {
	this.transform = new BufferedImage(this.originalImage.getWidth(), this.originalImage.getHeight(), 1);
	for (int i = 0; i < this.originalImage.getWidth(); ++i) {
		for (int j = 0; j < this.originalImage.getHeight(); ++j) {
			int col = 0;
			final int fcol = this.originalImage.getRGB(i, j);
			if ((fcol >>> d & 0x1) > 0) {
				col = 16777215;
			}
			this.transform.setRGB(i, j, col);
		}
	}
}
```
1.