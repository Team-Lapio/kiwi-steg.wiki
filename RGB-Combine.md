## CombineTransform.class (113 line)

```java
private int comb(int c1, int c2) {
        int r;
        int g;
        int b;
        switch(this.transNum) {
        case 0:
            return c1 ^ c2;
        case 1:
            return c1 | c2;
        case 2:
            return c1 & c2;
        case 3:
            return c1 + c2;
        case 4:
            r = (c1 & 16711680) + (c2 & 16711680) & 16711680;
            g = (c1 & '\uff00') + (c2 & '\uff00') & '\uff00';
            b = (c1 & 255) + (c2 & 255) & 255;
            return r | g | b;
        case 5:
            return c1 - c2;
        case 6:
            r = (c1 & 16711680) - (c2 & 16711680) & 16711680;
            g = (c1 & '\uff00') - (c2 & '\uff00') & '\uff00';
            b = (c1 & 255) - (c2 & 255) & 255;
            return r | g | b;
        case 7:
            return c1 * c2;
        case 8:
            r = (((c1 & 16711680) >> 16) * ((c2 & 16711680) >> 16) & 255) << 16;
            g = (((c1 & '\uff00') >> 8) * ((c2 & '\uff00') >> 8) & 255) << 8;
            b = (c1 & 255) * (c2 & 255) & 255;
            return r | g | b;
        case 9:
            if ((c1 & 16711680) > (c2 & 16711680)) {
                r = c1 & 16711680;
            } else {
                r = c2 & 16711680;
            }

            if ((c1 & '\uff00') > (c2 & '\uff00')) {
                g = c1 & '\uff00';
            } else {
                g = c2 & '\uff00';
            }

            if ((c1 & 255) > (c2 & 255)) {
                b = c1 & 255;
            } else {
                b = c2 & 255;
            }

            return r | g | b;
        case 10:
            if ((c1 & 16711680) < (c2 & 16711680)) {
                r = c1 & 16711680;
            } else {
                r = c2 & 16711680;
            }

            if ((c1 & '\uff00') < (c2 & '\uff00')) {
                g = c1 & '\uff00';
            } else {
                g = c2 & '\uff00';
            }

            if ((c1 & 255) < (c2 & 255)) {
                b = c1 & 255;
            } else {
                b = c2 & 255;
            }

            return r | g | b;
        default:
            return 0;
        }
    }
```

***

## getText (190 line)
```java
public String getText() {
        switch(this.transNum) {
        case 0:
            return "XOR";
        case 1:
            return "OR";
        case 2:
            return "AND";
        case 3:
            return "ADD";
        case 4:
            return "ADD (R,G,B separate)";
        case 5:
            return "SUB";
        case 6:
            return "SUB (R,G,B separate)";
        case 7:
            return "MUL";
        case 8:
            return "MUL (R,G,B separate)";
        case 9:
            return "Lightest (R, G, B separate)";
        case 10:
            return "Darkest (R, G, B separate)";
        case 11:
            return "Horizontal Interlace";
        case 12:
            return "Vertical Interlace";
        default:
            return "???";
        }
    }
```