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
Transform.java:33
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
Mask 값에는 -16777216 (0xFF000000), 16711680 (0x00FF0000), 65280 (0x0000FF00), 255 (0x000000FF)가 있다.

1. (i,j) = (s_width, s_height)
2. fcol = getRGB(i,j)
3. col = fcol & mask
4. col이 0xFFFFFF를 넘거나, 0x0 이하라면 signed bit shift를 한다.

결국엔 Mask에 따라서 Alpha 레어어, RGB 각각의 레이어를 표시하게 된다.

## Graybits
Transform.java:60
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

## RandomMap

이미지의 [ColorModel](https://github.com/Team-Lapio/kiwi-steg/wiki/%EC%9A%A9%EC%96%B4#colormodel)에 따라서 사용하는 Randommap 함수가 달라진다.
1. ComponentColorModel, PackedColorModel => random_colormap()
2. IndexColorModel => random_indexmap()

### random_colormap
Transform.java:74
```java
private void random_colormap() {
    final Random rnd = new Random();
    final int bm = rnd.nextInt(256);
    final int ba = rnd.nextInt(256);
    final int bx = rnd.nextInt(256);
    final int gm = rnd.nextInt(256);
    final int ga = rnd.nextInt(256);
    final int gx = rnd.nextInt(256);
    final int rm = rnd.nextInt(256);
    final int ra = rnd.nextInt(256);
    final int rx = rnd.nextInt(256);
    this.transform = new BufferedImage(this.originalImage.getWidth(), this.originalImage.getHeight(), 1);
    for (int i = 0; i < this.originalImage.getWidth(); ++i) {
        for (int j = 0; j < this.originalImage.getHeight(); ++j) {
            int col = 0;
            final int fcol = this.originalImage.getRGB(i, j);
            int b = (fcol & 0xFF) * bm;
            b = (b * bm ^ bx) + ba;
            int g = ((fcol & 0xFF00) >> 8) * gm;
            g = (g * gm ^ gx) + ga;
            int r = ((fcol & 0xFF0000) >> 16) * rm;
            r = (r * rm ^ rx) + ra;
            col = (r << 16) + (g << 8) + b + (fcol & 0xFF000000);
            this.transform.setRGB(i, j, col);
        }
    }
}
```

Alpha값은 그대로 있음

RGB값은....???? 그냥 존나게 섞어버리네? 와우

### random_indexmap
Transform.java:102
```java
private void random_indexmap() {
    final Random rnd = new Random();
    final IndexColorModel cm = (IndexColorModel)this.originalImage.getColorModel();
    final int[] gcs = cm.getComponentSize();
    int bits = gcs[0];
    if (gcs[1] > bits) {
        bits = gcs[1];
    }
    if (gcs[2] > bits) {
        bits = gcs[2];
    }
    final int size = cm.getMapSize();
    final byte[] r = new byte[size];
    final byte[] g = new byte[size];
    final byte[] b = new byte[size];
    cm.getReds(r);
    cm.getGreens(g);
    cm.getBlues(b);
    for (int i = 0; i < size; ++i) {
        r[i] = (byte)rnd.nextInt(256);
        g[i] = (byte)rnd.nextInt(256);
        b[i] = (byte)rnd.nextInt(256);
    }
    (this.transform = new BufferedImage(this.originalImage.getWidth(), this.originalImage.getHeight(), 13, new IndexColorModel(bits, size, r, g, b))).setData(this.originalImage.getRaster());
}
```
그냥 RGB값을 랜덤으로 세팅함ㅇㅇ