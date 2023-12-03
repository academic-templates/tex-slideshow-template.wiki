In order to generate `handout.pdf` with 3 slides per page:

```
$ pdfjam --a4paper --keepinfo --nup 2x3 --frame true --scale 0.92 --no-landscape --delta "0.2cm 0.3cm" --outfile handout.pdf slideshow.pdf
```