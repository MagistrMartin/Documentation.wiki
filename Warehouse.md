> Warehouse section contains important information detailing spec docs, various settings for items in the warehouse, documentation files for different pieces of hardware and so on.
It's main point is not to explain how everything works but to catalogue important details which might come in handy.

### Barcode scanners
We currently use [Zebra DS9208](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/product/ds9208-prg-en.pdf) as our barcode scanner when scanning EANs of products or when scanning QR codes and barcodes of order ids when picking or packing orders.
Make sure the keyboard is set to CS-QWERTZ on the computer which is connected to barcode scanner. Otherwise the input from the scanner won't be correct. 

### Scale
First step in packing the order is to weigh the entire order. This way we are able to spot if any of the products might be incorrectly picked or in different amount than was ordered. Secondly we use the weight to know how many KGs we need transported by Zasilkovna. 
The model of our scale is [Steinberg](https://www.expondo.cz/steinberg-systems-stolni-vaha-30-kg-1-g-21-x-27-cm-lcd-10030493) with the manual being linked [here](https://manuals.expondo.com/10030493). Its using RS-232 connection, which is then captured by a Python script and then emitted locally through an endpoint `:5000/weight`. The weight returned is in **grams**. 