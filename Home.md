# Welcome to the Javascript-floating-point-overview- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-wrapping-strict-mode-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-overloaded-plus-operator-/wiki)
***

One interesting feature in JavaScript is that it has no several types of numeric data. It has only one and that is "**number**". This can be viewed with operator [_**typeof**_](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Operators/typeof). 

All numbers are _**doubles**_ and with them _**integers**_ can be represented perfectly with up to 53 bits of precision.

Even though most arithmetic operations work with integers, real numbers, or a combination of the two, it is to say that the bitwise arithmetic operators work differently.

If there is a bitwise operator e.g. between two numbers than the system changes the numbers to 32-bit integers([two´s complement](https://en.wikipedia.org/wiki/Two%27s_complement), [big endian](https://en.wikipedia.org/wiki/Endianness)) by itself.

Floating-point numbers lack accuracy to an extend, because of a performance trade-off.

## Content

Starting "**index.html**" in a web browser should show a content as seen below.
<br/>
<br/>

![Figure 1](https://github.com/Incrementis/Javascript-floating-point-overview-/blob/master/wiki_images/Figure1.JPG)

<br/>
The first half of the picture above gives the options to calculate user defined integer into bits and vice versa.

The second half calculates some examples regarding the lack of accuracy of Floating-point number.


The results could be displayed as shown in the picture below. 
<br/>
<br/>

![Figure 2](https://github.com/Incrementis/Javascript-floating-point-overview-/blob/master/wiki_images/Figure2.jpg?raw=true) 

<br/>
The colored areas are just for a better readability in the wiki and are not part of the content. 

To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
