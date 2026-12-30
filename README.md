# MNIST in 79 bytes of Jelly

```
Z+Ɲ$9¡½µ_ƝæịI²µ⁹×þ6÷⁵ÆSḋ€µ⁺Æiµ“Ɲ?Ŀ⁷43:ƈi@Ẓ@Tm3ẇ¬u'4Ḳ×ġ¦ṆɱvƊñm$Ẓ=r}ẉ-§$’Bœs⁵ḋFM’
```

Reads one 28 x 28 matrix of 0-255 pixels and prints the digit. Weights included. 9,504 of 10,000 MNIST test images right (95.04%).

- `model79.jelly`: the program, 79 bytes in Jelly's code page, no final newline
- `model79.txt`: the same program as UTF-8, for reading

Run it with [Jelly](https://github.com/DennisMitchell/jellylanguage): `jelly f model79.jelly "[[0, 0, ...], ...]"`

The design is from [MancerAI's 80-byte program](https://x.com/MancerAI_/status/2137703007429263416), with 310 newly searched weight bits instead of 318.
