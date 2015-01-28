On the picture below is the description of the pins and components of this little beauty. When i first look at this board i was thinking, that will be an easy start. But i was very wrong. There is no documentation for this board at all. I then i found this picture. It's not much, but shows the basics. On the borders of this board are the pins marked as A0~15, B0~15, C0~3 and these are pins of port A, port B and port C. The four SWD pins are used for programmers/debugers like st-link, j-link... There are also a boot jumpers, which are very important because we need them to program the chip. If we want to program the chip we must put the pin that is far from reset button(that one which is closer to B11 and B10 port) to 1. 

[[images/STM32Mini-annotated.jpg]]

If you want to program this chip you can use an USB to TTL converter. I recommend one, like this on the picture below, because it has a lot of other signal, which may be beneficial in the future. For now i am using the one with CH340G chip on it and it works perfectly.

![USB2TTL CP2014](www.dropbox.com/s/xjfvpn3o4itznvi/cp2014.jpg)http://i01.i.aliimg.com/img/pb/295/686/709/709686295_283.jpg